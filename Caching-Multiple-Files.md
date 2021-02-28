Below program caches 4 files and prints their number of sequences and nucleobase counts while consuming 850MB VRAM on each of three graphics cards of development system:

```cpp
#include "FastaGeneIndexer.h"
#include "lib/CpuBenchmarker.h"
#include <random>


int main(int argC, char** argV)
{
    try
    {
    	FastaGeneIndexer cache[4];
		#pragma omp parallel for
    	for(int i=0;i<4;i++)
    	{

			bool debug = true;

			if(i==0)
				cache[i] = FastaGeneIndexer("./data/influenza.fna", debug); // 1.4GB
			else if(i==1)
				cache[i] = FastaGeneIndexer("./data/influenza.faa", debug); // 0.5 GB
			else if(i==2)
				cache[i] = FastaGeneIndexer("./data/vertebrate_mammalian_genomic.fna", debug); // 1.0 GB
			else if(i==3)
				cache[i] = FastaGeneIndexer("./data/homo_sapiens_chromosome.fa", debug); // 3.2GB
    	}

    	for(int i=0;i<4;i++)
    	{
			std::cout<< cache[i].n()<<std::endl;
			std::cout << cache[i].getSymbolCount('A') << std::endl;
			std::cout << cache[i].getSymbolCount('C') << std::endl;
			std::cout << cache[i].getSymbolCount('G') << std::endl;
			std::cout << cache[i].getSymbolCount('T') << std::endl;
    	}
    }
    catch(std::exception & e)
    {
        std::cout<< e.what() <<std::endl;
    }
    return 0;
}

```