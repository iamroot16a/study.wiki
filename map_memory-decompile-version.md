
```
#include<stdlib.h>
#define PAGE_SIZE 0x1000
#define PGDIR_SHIFT 39

#define SWAPPER_TABLE_SHIFT 30
#define PTRS_PER_PMD 512
#define PMD_TYPE_TABLE (3 << 0)

#define SWAPPER_BLOCK_SHIFT 21
#define SWAPPER_BLOCK_SIZE 0x200000ul

#define SWAPPER_MM_MMUFLAGS 0x711
typedef unsigned long long u64;

u64 idmap_ptrs_per_pgd = 512;

void compute_indices(u64 vstart, u64 vend, u64 shift, u64 ptrs, 
                     u64* istart, u64* iend, u64* count) 
{
	*iend = vend >> shift;
	*iend = *iend & (ptrs - 1);

	*istart = ptrs * *count;
	*iend += *istart;

	*istart = vstart >> shift;
	*istart = *istart & (ptrs - 1);

	*count = *iend - *istart;
}

void populate_entries(u64* tbl, u64* rtbl, u64 index, u64 eindex, 
                      u64 flags, u64 inc)
 {
	do {
		u64 tmp = *rtbl;
		u64* tmp_tbl = (u64*)(*tbl) + index;
		tmp |= flags;
		*tmp_tbl = tmp;
		index = index + 1;
		*rtbl += inc;

	} while (index <= eindex);
}

void map_memory(u64 tbl, u64 rtbl, 
           	u64 vstart, u64 vend, u64 flags, 
	        u64 phys, u64* pgds,u64* istart, u64* iend)
{
	
	u64 sv;
	u64 count;
	
	rtbl = tbl + PAGE_SIZE;
	
	sv = rtbl;
	count = 0;

	compute_indices(vstart, vend, PGDIR_SHIFT, *pgds, istart, iend, &count);
	populate_entries(&tbl, &rtbl, *istart, *iend, PMD_TYPE_TABLE, PAGE_SIZE);

	tbl = sv;
	sv = rtbl;

	compute_indices(vstart, vend, SWAPPER_TABLE_SHIFT, PTRS_PER_PMD, istart, iend, &count);
	populate_entries(&tbl, &rtbl, *istart, *iend, PMD_TYPE_TABLE, PAGE_SIZE);

	tbl = sv;

	compute_indices(vstart, vend, SWAPPER_BLOCK_SHIFT, *pgds, istart, iend, &count);
	count = phys & (~(SWAPPER_BLOCK_SIZE - 1ul));
	populate_entries(&tbl, &count, *istart, *iend, flags, SWAPPER_BLOCK_SIZE);
}

int main() 
{
	u64 tbl, rtbl = NULL;
	u64 vstart, vend;
	u64 phys;
	u64 pgds;
	u64 istart, iend;
	u64* free_tbl;

	/* idmap page table */
	free_tbl = (u64*)malloc(PAGE_SIZE * 10);
	tbl = ((u64)free_tbl + PAGE_SIZE) & 0xFFFFFFFFFFFFF000ul;
	vstart = 0x40b8d000;
	vend = 0x40b8d658;
	phys = vstart;
	pgds = idmap_ptrs_per_pgd;
	map_memory(tbl, rtbl, vstart, vend, SWAPPER_MM_MMUFLAGS, phys, &pgds, &istart, &iend);
	free(free_tbl);

	/* init page table */
	free_tbl = (u64*)malloc(PAGE_SIZE * 10); 
	tbl = ((u64)free_tbl + PAGE_SIZE) & 0xFFFFFFFFFFFFF000ul;
	vstart = 0xffff000010080000;
	vend = 0xffff0000114a0000;
	phys = 0x40080000;
	pgds = idmap_ptrs_per_pgd;
	map_memory(tbl, rtbl, vstart, vend, SWAPPER_MM_MMUFLAGS, phys, &pgds, &istart, &iend);
	free(free_tbl);
	return 0;
}
```