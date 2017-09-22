- SDSoC: 2017.2 
- Platform: Zybo (@ 100 MHz)

### 0. malloc()

```C
#include <iostream>
#include "ap_int.h"
#include <stdlib.h>

#define		_IMG_MAX_COLS_		1920
#define		_IMG_MAX_ROWS_		1080

typedef 	unsigned char		data_t;

#pragma SDS data access_pattern(src:SEQUENTIAL, dst:SEQUENTIAL)
//#pragma SDS data zero_copy(src[0:_IMG_MAX_ROWS_*_IMG_MAX_COLS_], dst[0:_IMG_MAX_ROWS_*_IMG_MAX_COLS_])
void hw(data_t src[_IMG_MAX_ROWS_*_IMG_MAX_COLS_], data_t dst[_IMG_MAX_ROWS_*_IMG_MAX_COLS_])
{
	for(ap_uint<11> r = 0; r < _IMG_MAX_ROWS_; r++){
		for(ap_uint<11> c = 0; c < _IMG_MAX_COLS_; c++){
#pragma HLS PIPELINE
			dst[r*_IMG_MAX_COLS_ + c] = src[r*_IMG_MAX_COLS_ + c];
		}
	}
}

int main(int argc, char* argv[])
{

	data_t* src = (data_t*) malloc(_IMG_MAX_ROWS_*_IMG_MAX_COLS_*sizeof(data_t));
	data_t* dst = (data_t*) malloc(_IMG_MAX_ROWS_*_IMG_MAX_COLS_*sizeof(data_t));

	hw(src, dst);

	free(src);
	free(dst);

	return 0;
}
```

__Estimated cycles:__ 15602928

__Resource utilization__

| Resource | Used (Total) | Used (HLS) | Available |
|:--------:|-------------:|-----------:|----------:|
|DSP       |0             |0           |80         |
|BRAM      |8             |0           |120        |
|LUT       |4348          |141         |17500      |
|FF        |5625          |27          |35200      |


__Data Motion Network__

| IP Port | Direction | Declared Size (bytes) | Pragmas | Connection |
|:-------:|:---------:|----------------------:|:-------:|:----------:|
|src      |IN         | 2073600*1             |         | ps7_S_AXI_ACP:AXIDMA_SG |
|dst      |IN         | 2073600*1             |         | ps7_S_AXI_ACP:AXIDMA_SG  |


__Accelerator Callsites__

| IP Port | Transfer Size (bytes) | Paged or Contiguous | Datamover Setup Time| Transfer Time |
|:-------:|----------------------:|:-------------------:|--------------------:|--------------:|
|src      |2073600                | paged               | 2117715             | 3659437       |
|dst      |2073600                | paged               | 2117715             | 3659437       |

***
### 1.

```C
#include <iostream>
#include "sds_lib.h"
#include "ap_int.h"

#define		_IMG_MAX_COLS_		1920
#define		_IMG_MAX_ROWS_		1080

typedef 	unsigned char		data_t;

#pragma SDS data access_pattern(src:SEQUENTIAL, dst:SEQUENTIAL)
void hw(data_t src[_IMG_MAX_ROWS_*_IMG_MAX_COLS_], data_t dst[_IMG_MAX_ROWS_*_IMG_MAX_COLS_])
{
	for(ap_uint<11> r = 0; r < _IMG_MAX_ROWS_; r++){
		for(ap_uint<11> c = 0; c < _IMG_MAX_COLS_; c++){
#pragma HLS PIPELINE
			dst[r*_IMG_MAX_COLS_ + c] = src[r*_IMG_MAX_COLS_ + c];
		}
	}
}

int main(int argc, char* argv[])
{
	data_t* src = (data_t*) sds_alloc(_IMG_MAX_ROWS_*_IMG_MAX_COLS_*sizeof(data_t));
	data_t* dst = (data_t*) sds_alloc(_IMG_MAX_ROWS_*_IMG_MAX_COLS_*sizeof(data_t));

	hw(src, dst);

	sds_free(src);
	sds_free(dst);

	return 0;
}
```

__Estimated cycles:__ 13482167

__Resource utilization__

| Resource | Used (Total) | Used (HLS) | Available |
|:--------:|-------------:|-----------:|----------:|
|DSP       |0             |0           |80         |
|BRAM      |16            |0           |120        |
|LUT       |8555          |141         |17500      |
|FF        |11223         |27          |35200      |


__Data Motion Network__

| IP Port | Direction | Declared Size (bytes) | Pragmas | Connection |
|:-------:|:---------:|----------------------:|:-------:|:----------:|
|src      |IN         | 2073600*1             |         | ps7_S_AXI_ACP:AXIDMA_SIMPLE |
|dst      |IN         | 2073600*1             |         | ps7_S_AXI_ACP:AXIDMA_SIMPLE |


__Accelerator Callsites__

| IP Port | Transfer Size (bytes) | Paged or Contiguous | Datamover Setup Time| Transfer Time |
|:-------:|----------------------:|:-------------------:|--------------------:|--------------:|
|src      |2073600                | contiguous          | 1154                | 3457182       |
|dst      |2073600                | contiguous          | 1154                | 3457182       |


***
### 1.5

```C
#include <iostream>
#include "sds_lib.h"
#include "ap_int.h"

#define		_IMG_MAX_COLS_		1920
#define		_IMG_MAX_ROWS_		1080

typedef 	unsigned char		data_t;

#pragma SDS data access_pattern(src:SEQUENTIAL, dst:SEQUENTIAL)
void hw(data_t src[_IMG_MAX_ROWS_*_IMG_MAX_COLS_], data_t dst[_IMG_MAX_ROWS_*_IMG_MAX_COLS_])
{
#ifdef __SDSVHLS__
	data_t tmp[_IMG_MAX_ROWS_*_IMG_MAX_COLS_];
#else
	data_t* tmp;
	tmp = new data_t [_IMG_MAX_ROWS_*_IMG_MAX_COLS_];
#endif

#pragma HLS DATAFLOW

	for(ap_uint<11> r = 0; r < _IMG_MAX_ROWS_; r++){
		for(ap_uint<11> c = 0; c < _IMG_MAX_COLS_; c++){
#pragma HLS PIPELINE
			tmp[r*_IMG_MAX_COLS_ + c] = src[r*_IMG_MAX_COLS_ + c];
		}
	}

	for(ap_uint<11> r = 0; r < _IMG_MAX_ROWS_; r++){
		for(ap_uint<11> c = 0; c < _IMG_MAX_COLS_; c++){
#pragma HLS PIPELINE
			dst[r*_IMG_MAX_COLS_ + c] = tmp[r*_IMG_MAX_COLS_ + c];
		}
	}

#ifndef __SDSVHLS__
	delete [] tmp;
#endif
}

int main(int argc, char* argv[])
{
	data_t* src = (data_t*) sds_alloc/*_non_cacheable*/(_IMG_MAX_ROWS_*_IMG_MAX_COLS_*sizeof(data_t));
	data_t* dst = (data_t*) sds_alloc/*_non_cacheable*/(_IMG_MAX_ROWS_*_IMG_MAX_COLS_*sizeof(data_t));

	hw(src, dst);

	sds_free(src);
	sds_free(dst);

	return 0;
}
```

__Estimated cycles:__ 13482174

__Resource utilization__

| Resource | Used (Total) | Used (HLS) | Available |
|:--------:|-------------:|-----------:|----------:|
|DSP       |0             |0           |80         |
|BRAM      |16            |0           |120        |
|LUT       |8556          |342         |17500      |
|FF        |11255         |59          |35200      |


__Data Motion Network__

| IP Port | Direction | Declared Size (bytes) | Pragmas | Connection |
|:-------:|:---------:|----------------------:|:-------:|:----------:|
|src      |IN         | 2073600*1             |         | ps7_S_AXI_ACP:AXIDMA_SIMPLE |
|dst      |IN         | 2073600*1             |         | ps7_S_AXI_ACP:AXIDMA_SIMPLE |


__Accelerator Callsites__

| IP Port | Transfer Size (bytes) | Paged or Contiguous | Datamover Setup Time| Transfer Time |
|:-------:|----------------------:|:-------------------:|--------------------:|--------------:|
|src      |2073600                | contiguous          | 1154                | 3457182       |
|dst      |2073600                | contiguous          | 1154                | 3457182       |


***
### 2. 

```C
#include <iostream>
#include "sds_lib.h"
#include "ap_int.h"

#define		_IMG_MAX_COLS_		1920
#define		_IMG_MAX_ROWS_		1080

typedef 	unsigned char		data_t;

#pragma SDS data access_pattern(src:SEQUENTIAL, dst:SEQUENTIAL)
void hw(data_t src[_IMG_MAX_ROWS_*_IMG_MAX_COLS_], data_t dst[_IMG_MAX_ROWS_*_IMG_MAX_COLS_])
{
	for(ap_uint<11> r = 0; r < _IMG_MAX_ROWS_; r++){
		for(ap_uint<11> c = 0; c < _IMG_MAX_COLS_; c++){
#pragma HLS PIPELINE
			dst[r*_IMG_MAX_COLS_ + c] = src[r*_IMG_MAX_COLS_ + c];
		}
	}
}

int main(int argc, char* argv[])
{

	data_t* src = (data_t*) sds_alloc_non_cacheable(_IMG_MAX_ROWS_*_IMG_MAX_COLS_*sizeof(data_t));
	data_t* dst = (data_t*) sds_alloc_non_cacheable(_IMG_MAX_ROWS_*_IMG_MAX_COLS_*sizeof(data_t));

	hw(src, dst);

	sds_free(src);
	sds_free(dst);

	return 0;
}
```

__Estimated cycles:__ 13482147

__Resource utilization__

| Resource | Used (Total) | Used (HLS) | Available |
|:--------:|-------------:|-----------:|----------:|
|DSP       |0             |0           |80         |
|BRAM      |16            |0           |120        |
|LUT       |8555          |141         |17500      |
|FF        |11223         |27          |35200      |


__Data Motion Network__

| IP Port | Direction | Declared Size (bytes) | Pragmas | Connection |
|:-------:|:---------:|----------------------:|:-------:|:----------:|
|src      |IN         | 2073600*1             |         | ps7_S_AXI_HP0:AXIDMA_SIMPLE |
|dst      |IN         | 2073600*1             |         | ps7_S_AXI_HP0:AXIDMA_SIMPLE |


__Accelerator Callsites__

| IP Port | Transfer Size (bytes) | Paged or Contiguous | Datamover Setup Time| Transfer Time |
|:-------:|----------------------:|:-------------------:|--------------------:|--------------:|
|src      |2073600                | contiguous          | 1134                | 3457194       |
|dst      |2073600                | contiguous          | 1134                | 3457194       |


***
### 3.

```C
#include <iostream>
#include "ap_int.h"
#include <stdlib.h>

#define		_IMG_MAX_COLS_		1920
#define		_IMG_MAX_ROWS_		1080

typedef 	int		data_t;


#pragma SDS data access_pattern(src:SEQUENTIAL, dst:SEQUENTIAL)
#pragma SDS data zero_copy(src[0:_IMG_MAX_ROWS_*_IMG_MAX_COLS_], dst[0:_IMG_MAX_ROWS_*_IMG_MAX_COLS_])
void hw(data_t src[_IMG_MAX_ROWS_*_IMG_MAX_COLS_], data_t dst[_IMG_MAX_ROWS_*_IMG_MAX_COLS_])
{
	for(ap_uint<11> r = 0; r < _IMG_MAX_ROWS_; r++){
		for(ap_uint<11> c = 0; c < _IMG_MAX_COLS_; c++){
#pragma HLS PIPELINE
			dst[r*_IMG_MAX_COLS_ + c] = src[r*_IMG_MAX_COLS_ + c];
		}
	}
}

int main(int argc, char* argv[])
{

	data_t* src = (data_t*) malloc(_IMG_MAX_ROWS_*_IMG_MAX_COLS_*sizeof(data_t));
	data_t* dst = (data_t*) malloc(_IMG_MAX_ROWS_*_IMG_MAX_COLS_*sizeof(data_t));

	hw(src, dst);

	free(src);
	free(dst);

	return 0;
}
```

__Estimated cycles:__ 94349532

__Resource utilization__

| Resource | Used (Total) | Used (HLS) | Available |
|:--------:|-------------:|-----------:|----------:|
|DSP       |0             |0           |80         |
|BRAM      |2             |0           |120        |
|LUT       |3584          |3584        |17500      |
|FF        |3869          |3869        |35200      |


__Data Motion Network__

| IP Port | Direction | Declared Size (bytes) | Pragmas | Connection |
|:-------:|:---------:|----------------------:|:-------:|:----------:|
|src      |IN         | 2073600*4             | length:(1080*1920) data_mover:zero_copy |ps7_S_AXI_HP0:AXIMM:0xC |
|dst      |IN         | 2073600*4             | length:(1080*1920) data_mover:zero_copy |ps7_S_AXI_HP0:AXIMM:0xC |


__Accelerator Callsites__

| IP Port | Transfer Size (bytes) | Paged or Contiguous | Datamover Setup Time| Transfer Time |
|:-------:|----------------------:|:-------------------:|--------------------:|--------------:|
|src      |(1080*1920) * 4        | paged               | 684                 | 13934301      |
|dst      |(1080*1920) * 4        | paged               | 684                 | 13934301      |


***
### 4

```C
#include <iostream>
#include "ap_int.h"
#include <stdlib.h>

#define		_IMG_MAX_COLS_		1920
#define		_IMG_MAX_ROWS_		1080

typedef 	int		data_t;

#pragma SDS data access_pattern(src:SEQUENTIAL, dst:SEQUENTIAL)
void hw(data_t src[_IMG_MAX_ROWS_*_IMG_MAX_COLS_], data_t dst[_IMG_MAX_ROWS_*_IMG_MAX_COLS_])
{
	for(ap_uint<11> r = 0; r < _IMG_MAX_ROWS_; r++){
		for(ap_uint<11> c = 0; c < _IMG_MAX_COLS_; c++){
#pragma HLS PIPELINE
			dst[r*_IMG_MAX_COLS_ + c] = src[r*_IMG_MAX_COLS_ + c];
		}
	}
}

int main(int argc, char* argv[])
{

	data_t* src = (data_t*) malloc(_IMG_MAX_ROWS_*_IMG_MAX_COLS_*sizeof(data_t));
	data_t* dst = (data_t*) malloc(_IMG_MAX_ROWS_*_IMG_MAX_COLS_*sizeof(data_t));

	hw(src, dst);

	free(src);
	free(dst);

	return 0;
}
```

__Estimated cycles:__ 31554498

__Resource utilization__

| Resource | Used (Total) | Used (HLS) | Available |
|:--------:|-------------:|-----------:|----------:|
|DSP       |0             |0           |80         |
|BRAM      |8             |0           |120        |
|LUT       |4348          |141         |17500      |
|FF        |5625          |27          |35200      |


__Data Motion Network__

| IP Port | Direction | Declared Size (bytes) | Pragmas | Connection |
|:-------:|:---------:|----------------------:|:-------:|:----------:|
|src      |IN         | 2073600*4             |         | ps7_S_AXI_ACP:AXIDMA_SG |
|dst      |IN         | 2073600*4             |         | ps7_S_AXI_ACP:AXIDMA_SG |


__Accelerator Callsites__

| IP Port | Transfer Size (bytes) | Paged or Contiguous | Datamover Setup Time| Transfer Time |
|:-------:|----------------------:|:-------------------:|--------------------:|--------------:|
|src      |8294400                | paged               | 684                 | 14610563      |
|dst      |8294400                | paged               | 684                 | 14610563      |


***
### 5.

```C
#include <iostream>
#include "sds_lib.h"
#include "ap_int.h"

#define		_IMG_MAX_COLS_		1920
#define		_IMG_MAX_ROWS_		1080

typedef 	int		data_t;

#pragma SDS data access_pattern(src:SEQUENTIAL, dst:SEQUENTIAL)
void hw(data_t src[_IMG_MAX_ROWS_*_IMG_MAX_COLS_], data_t dst[_IMG_MAX_ROWS_*_IMG_MAX_COLS_])
{
	for(ap_uint<11> r = 0; r < _IMG_MAX_ROWS_; r++){
		for(ap_uint<11> c = 0; c < _IMG_MAX_COLS_; c++){
#pragma HLS PIPELINE
			dst[r*_IMG_MAX_COLS_ + c] = src[r*_IMG_MAX_COLS_ + c];
		}
	}
}


int main(int argc, char* argv[])
{

	data_t* src = (data_t*) sds_alloc_non_cacheable(_IMG_MAX_ROWS_*_IMG_MAX_COLS_*sizeof(data_t));
	data_t* dst = (data_t*) sds_alloc_non_cacheable(_IMG_MAX_ROWS_*_IMG_MAX_COLS_*sizeof(data_t));

	hw(src, dst);

	sds_free(src);
	sds_free(dst);

	return 0;
}
```

__Estimated cycles:__ 13831198

__Resource utilization__

| Resource | Used (Total) | Used (HLS) | Available |
|:--------:|-------------:|-----------:|----------:|
|DSP       |0             |0           |80         |
|BRAM      |16            |0           |120        |
|LUT       |8555          |141         |17500      |
|FF        |11223         |27          |35200      |


__Data Motion Network__

| IP Port | Direction | Declared Size (bytes) | Pragmas | Connection |
|:-------:|:---------:|----------------------:|:-------:|:----------:|
|src      |IN         | 2073600*4             |         | ps7_S_AXI_ACP:AXIDMA_SG |
|dst      |IN         | 2073600*4             |         | ps7_S_AXI_ACP:AXIDMA_SG |


__Accelerator Callsites__

| IP Port | Transfer Size (bytes) | Paged or Contiguous | Datamover Setup Time| Transfer Time |
|:-------:|----------------------:|:-------------------:|--------------------:|--------------:|
|src      |8294400                | paged               | 8468569             | 14610563      |
|dst      |8294400                | paged               | 8468569             | 14610563      |


***
### 5.5

```C
#include <iostream>
#include "sds_lib.h"
#include "ap_int.h"

#define		_IMG_MAX_COLS_		1920
#define		_IMG_MAX_ROWS_		1080

typedef 	int		data_t;

#pragma SDS data access_pattern(src:SEQUENTIAL, dst:SEQUENTIAL)
void hw(data_t src[_IMG_MAX_ROWS_*_IMG_MAX_COLS_], data_t dst[_IMG_MAX_ROWS_*_IMG_MAX_COLS_])
{
#ifdef __SDSVHLS__
	data_t tmp[_IMG_MAX_ROWS_*_IMG_MAX_COLS_];
#else
	data_t* tmp;
	tmp = new data_t [_IMG_MAX_ROWS_*_IMG_MAX_COLS_];
#endif

#pragma HLS DATAFLOW

	for(ap_uint<11> r = 0; r < _IMG_MAX_ROWS_; r++){
		for(ap_uint<11> c = 0; c < _IMG_MAX_COLS_; c++){
#pragma HLS PIPELINE
			tmp[r*_IMG_MAX_COLS_ + c] = src[r*_IMG_MAX_COLS_ + c];
		}
	}

	for(ap_uint<11> r = 0; r < _IMG_MAX_ROWS_; r++){
		for(ap_uint<11> c = 0; c < _IMG_MAX_COLS_; c++){
#pragma HLS PIPELINE
			dst[r*_IMG_MAX_COLS_ + c] = tmp[r*_IMG_MAX_COLS_ + c];
		}
	}

#ifndef __SDSVHLS__
	delete [] tmp;
#endif
}

int main(int argc, char* argv[])
{
	data_t* src = (data_t*) sds_alloc(_IMG_MAX_ROWS_*_IMG_MAX_COLS_*sizeof(data_t));
	data_t* dst = (data_t*) sds_alloc(_IMG_MAX_ROWS_*_IMG_MAX_COLS_*sizeof(data_t));

	hw(src, dst);

	sds_free(src);
	sds_free(dst);

	return 0;
}
```

__Estimated cycles:__ 13831756

__Resource utilization__

| Resource | Used (Total) | Used (HLS) | Available |
|:--------:|-------------:|-----------:|----------:|
|DSP       |0             |0           |80         |
|BRAM      |16            |0           |120        |
|LUT       |8756          |342         |17500      |
|FF        |11255         |59          |35200      |


__Data Motion Network__

| IP Port | Direction | Declared Size (bytes) | Pragmas | Connection |
|:-------:|:---------:|----------------------:|:-------:|:----------:|
|src      |IN         | 2073600*1             |         | ps7_S_AXI_ACP:AXIDMA_SIMPLE  |
|dst      |IN         | 2073600*1             |         | ps7_S_AXI_ACP:AXIDMA_SIMPLE  |


__Accelerator Callsites__

| IP Port | Transfer Size (bytes) | Paged or Contiguous | Datamover Setup Time| Transfer Time |
|:-------:|----------------------:|:-------------------:|--------------------:|--------------:|
|src      |8294400                | PHYSICAL_CONTIGUOUS | 1154                | 3457182       |
|dst      |8294400                | PHYSICAL_CONTIGUOUS | 1154                | 3457182       |




***
### 6.

```C
#include <iostream>
#include "sds_lib.h"
#include "ap_int.h"

#define		_IMG_MAX_COLS_		1920
#define		_IMG_MAX_ROWS_		1080

typedef 	int		data_t;

#pragma SDS data access_pattern(src:SEQUENTIAL, dst:SEQUENTIAL)
#pragma SDS data mem_attribute(src:PHYSICAL_CONTIGUOUS, dst:PHYSICAL_CONTIGUOUS)
void hw(data_t src[_IMG_MAX_ROWS_*_IMG_MAX_COLS_], data_t dst[_IMG_MAX_ROWS_*_IMG_MAX_COLS_])
{
	for(ap_uint<11> r = 0; r < _IMG_MAX_ROWS_; r++){
		for(ap_uint<11> c = 0; c < _IMG_MAX_COLS_; c++){
#pragma HLS PIPELINE
			dst[r*_IMG_MAX_COLS_ + c] = src[r*_IMG_MAX_COLS_ + c];
		}
	}
}

int main(int argc, char* argv[])
{

	data_t* src = (data_t*) sds_alloc_non_cacheable(_IMG_MAX_ROWS_*_IMG_MAX_COLS_*sizeof(data_t));
	data_t* dst = (data_t*) sds_alloc_non_cacheable(_IMG_MAX_ROWS_*_IMG_MAX_COLS_*sizeof(data_t));

	hw(src, dst);

	sds_free(src);
	sds_free(dst);

	return 0;
}
```

__Estimated cycles:__ 80877197

__Resource utilization__

| Resource | Used (Total) | Used (HLS) | Available |
|:--------:|-------------:|-----------:|----------:|
|DSP       |0             |0           |80         |
|BRAM      |8             |0           |120        |
|LUT       |4348          |141         |17500      |
|FF        |5625          |27          |35200      |


__Data Motion Network__

| IP Port | Direction | Declared Size (bytes) | Pragmas | Connection |
|:-------:|:---------:|----------------------:|:-------:|:----------:|
|src      |IN         | 2073600*4             | mem_attribute:PHYSICAL_CONTIGUOUS | ps7_S_AXI_HP0:AXIDMA_SG |
|dst      |IN         | 2073600*4             | mem_attribute:PHYSICAL_CONTIGUOUS | ps7_S_AXI_HP0:AXIDMA_SG |


__Accelerator Callsites__

| IP Port | Transfer Size (bytes) | Paged or Contiguous | Datamover Setup Time| Transfer Time |
|:-------:|----------------------:|:-------------------:|--------------------:|--------------:|
|src      |8294400                | PHYSICAL_CONTIGUOUS | 26956800            | 26956800      |
|dst      |8294400                | PHYSICAL_CONTIGUOUS | 26956800            | 26956800      |


***
### 6.5

```C
#include <iostream>
#include "sds_lib.h"
#include "ap_int.h"

#define		_IMG_MAX_COLS_		1920
#define		_IMG_MAX_ROWS_		1080

typedef 	int		data_t;

#pragma SDS data access_pattern(src:SEQUENTIAL, dst:SEQUENTIAL)
void hw(data_t src[_IMG_MAX_ROWS_*_IMG_MAX_COLS_], data_t dst[_IMG_MAX_ROWS_*_IMG_MAX_COLS_])
{
#ifdef __SDSVHLS__
	data_t tmp[_IMG_MAX_ROWS_*_IMG_MAX_COLS_];
#else
	data_t* tmp;
	tmp = new data_t [_IMG_MAX_ROWS_*_IMG_MAX_COLS_];
#endif

#pragma HLS DATAFLOW

	for(ap_uint<11> r = 0; r < _IMG_MAX_ROWS_; r++){
		for(ap_uint<11> c = 0; c < _IMG_MAX_COLS_; c++){
#pragma HLS PIPELINE
			tmp[r*_IMG_MAX_COLS_ + c] = src[r*_IMG_MAX_COLS_ + c];
		}
	}

	for(ap_uint<11> r = 0; r < _IMG_MAX_ROWS_; r++){
		for(ap_uint<11> c = 0; c < _IMG_MAX_COLS_; c++){
#pragma HLS PIPELINE
			dst[r*_IMG_MAX_COLS_ + c] = tmp[r*_IMG_MAX_COLS_ + c];
		}
	}

#ifndef __SDSVHLS__
	delete [] tmp;
#endif
}

int main(int argc, char* argv[])
{
	data_t* src = (data_t*) sds_alloc_non_cacheable(_IMG_MAX_ROWS_*_IMG_MAX_COLS_*sizeof(data_t));
	data_t* dst = (data_t*) sds_alloc_non_cacheable(_IMG_MAX_ROWS_*_IMG_MAX_COLS_*sizeof(data_t));

	hw(src, dst);

	sds_free(src);
	sds_free(dst);

	return 0;
}
```

__Estimated cycles:__ 13831198

__Resource utilization__

| Resource | Used (Total) | Used (HLS) | Available |
|:--------:|-------------:|-----------:|----------:|
|DSP       |0             |0           |80         |
|BRAM      |8             |0           |120        |
|LUT       |8756          |342         |17500      |
|FF        |11255         |59          |35200      |


__Data Motion Network__

| IP Port | Direction | Declared Size (bytes) | Pragmas | Connection |
|:-------:|:---------:|----------------------:|:-------:|:----------:|
|src      |IN         | 2073600*4             |         | ps7_S_AXI_HP0:AXIDMA_SIMPLE |
|dst      |IN         | 2073600*4             |         | ps7_S_AXI_HP0:AXIDMA_SIMPLE |


__Accelerator Callsites__

| IP Port | Transfer Size (bytes) | Paged or Contiguous | Datamover Setup Time| Transfer Time |
|:-------:|----------------------:|:-------------------:|--------------------:|--------------:|
|src      |8294400                | contiguous          | 1518                | 13825565      |
|dst      |8294400                | contiguous          | 1518                | 13825565      |
