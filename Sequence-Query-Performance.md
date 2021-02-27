With a 1.4GB test file (influenza.fna) and FX8150 (3.6GHz, no turbo):

```
init: 19891234749 nanoseconds    
sequence query (sequential-access latency benchmark, single thread): 19885696276 nanoseconds     
(bandwidth = 65.41 MB/s)      (throughput = 24322.42 nanoseconds per iteration) 

sub-sequence query (random-access latency benchmark, single thread): 32333849510 nanoseconds     
(bandwidth = 40.23 MB/s)      (throughput = 39547.90 nanoseconds per iteration) 

sub-sequence query (random-access latency benchmark, multi thread): 5175472017 nanoseconds     
(bandwidth = 251.33 MB/s)      (throughput = 6330.18 nanoseconds per iteration)

```

```cpp
#include "FastaGeneIndexer.h"
#include "CpuBenchmarker.h"
#include <random>
int main(int argC, char** argV)
{
    try
    {
        bool debug = true;
        FastaGeneIndexer cache("./data/influenza.fna", debug);

        size_t n = cache.n();
        size_t byteCount = 0;
        {
        	CpuBenchmarker bench(0,"init");
        	for(int i=0;i<n;i++)
        	{
        		std::string str = cache.getSequence(i);
        		byteCount += str.length();

        	}
        }

        {
        	CpuBenchmarker bench(byteCount,"sequence query (sequential-access latency benchmark, single thread)",n);
        	for(int i=0;i<n;i++)
        	{
        		std::string str = cache.getSequence(i);
        	}
        }

        {
        	CpuBenchmarker bench(byteCount,"sub-sequence query (random-access latency benchmark, single thread)",n);
        	for(int i=0;i<n;i++)
        	{
            	auto f = [](const int & min, const int & max) {
            	    static thread_local std::mt19937 generator;
            	    std::uniform_int_distribution<int> distribution(min,max);
            	    return distribution(generator);
            	};

        		std::string str = cache.getSequence(f(0,n-1));
        	}
        }


        {
        	CpuBenchmarker bench(byteCount,"sub-sequence query (random-access latency benchmark, multi thread)",n);

			#pragma omp parallel for
        	for(int i=0;i<n;i++)
        	{
            	auto f = [](const int & min, const int & max) {
            	    static thread_local std::mt19937 generator;
            	    std::uniform_int_distribution<int> distribution(min,max);
            	    return distribution(generator);
            	};

        		std::string str = cache.getSequence(f(0,n-1));
        	}
        }
    }
    catch(std::exception & e)
    {
        std::cout<< e.what() <<std::endl;
    }
    return 0;
}

```
