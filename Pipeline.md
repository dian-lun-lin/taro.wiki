```cpp
#include <taro.hpp>
#include <taro/await/pipeline.hpp>
#include <taro/await/cuda.hpp>
#include <taro/algorithm/cuda.hpp>
#include <vector>
#include <algorithm>
#include <numeric>

// --------------------------------------------------------
// Testcase:: Pipeline
// --------------------------------------------------------

template <typename T>
__global__
void count(T* count) {
  unsigned idx = blockIdx.x * blockDim.x + threadIdx.x;
  if(idx == 0) {
    ++(*count);
  }
}

void pipeline(size_t num_threads, size_t num_streams, size_t num_pipes, size_t num_lines, size_t num_tokens) {
  int* counter;
  cudaMallocManaged(&counter, num_tokens * sizeof(int));
  cudaMemset(counter, 0, num_tokens * sizeof(int));

  taro::Taro taro{num_threads};
  auto pipeline = taro.pipeline(num_pipes, num_lines, num_tokens);
  auto cuda = taro.cuda_await(num_streams);

  // first pipe
  pipeline.set_pipe(0, [counter, &cuda, &pipeline]() -> taro::Coro {
    size_t token = pipeline.fetch_token();
    for(;token < pipeline.num_tokens(); token = pipeline.fetch_token()) {

      REQUIRE(*(counter + token) == 0); 

      co_await cuda.until_callback([=](cudaStream_t st) {
        count<<<8, 32, 0, st>>>(counter + token);
      });

      REQUIRE(*(counter + token) == 1); 

      co_await pipeline.step();
    }

    pipeline.stop();

  });

  for(size_t p = 1; p < num_pipes; ++p) {
    pipeline.set_pipe(p, [p, counter, &cuda, &pipeline]() -> taro::Coro {
      while(1) {
        size_t token = pipeline.token();

        REQUIRE(*(counter + token) == p); 

        co_await cuda.until_callback([=](cudaStream_t st) {
          count<<<8, 32, 0, st>>>(counter + token);
        });

        REQUIRE(*(counter + token) == p + 1); 

        co_await pipeline.step();
      }
    });
  }

  REQUIRE(taro.is_DAG());
  taro.schedule();
  taro.wait(); 
  cudaFree(counter);
}
```