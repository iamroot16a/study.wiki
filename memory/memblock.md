> [[HOME]](https://github.com/iamroot16a/study/wiki/home)

㉠㉡㉢㉣㉤㉥㉦㉧㉨㉩㉪㉫㉬㉭  
㉮㉯㉰㉱㉲㉳㉴㉵㉶㉷㉸㉹㉺㉻  

# memblock

## 목적
* LMB(Logical Memory Block) 이라고 불리기도 한다.  
* 다른 커널 할당자가 준비되기 전에 사용하는 메모리 할당자 이다.  
* 전체 메모리를 관리한다.  
* 메모리 설정은 FDT의 memory{ device_type="memory"; reg = <0x0 0x3c000000>;} 같은 노드로 추가된다.  


## 구조
* memory 타입  
    * FDT에의 설정된 일부 메모리만을 사용한다. 
    * regions[] 배열은 128개 영역을 사용하고, 추후 2배 단위로 확장된다.  
* reserved 타입  
    * 사용중이거나 사용할 물리 메모리 영역을 등록하여 사용한다.
    * regions[] 배열은 128개 영역을 사용하고, 추후 2배 단위로 확장된다.  
* physmem 타입  
    * 2014년에 추가된 타입이다.  
    * 물리적으로 감지된 메모리 영역을 등록하여 사용되고 이 값은 추후 수정되지 않는다.  
    * 실제 물리 메모리 전체 크기를 등록하여 사용할 계획으로 코드가 추가되었다.  
        * 참고. memory 타입은 FDT에의 설정된 일부 메모리를 사용한다.  
    * 현재 s390 아키텍처에서 사용하고 있다.  
    * regions[] 배열은 4개의 엔트리를 사용한다.  

## Configs
### CONFIG_HAVE_MEMBLOCK_PHYS_MAP
* 2014년 1월 kernel 3.16-rc1에 추가된 옵션
* physmem 타입을 사용하도록 하며 전체 메모리를 사용한다.
### CONFIG_ARCH_DISCARD_MEMBLOCK
* 커널 메모리 절약을 위해 memblock을 부트 프로세스 이후 제거(DISCARD) 시킬 수 있게 링커를 설정 한다.
* 이 옵션은 memblock 데이터가 .meminit.text 및 .meminit.data 섹션에 위치하도록 만든다.
* 이 옵션은 사용하지 않으면 memblock은 .text 및 .data 섹션에 위치하고 항상 메모리에 존재한다.
* memblock 제거는 memblock_discard() 함수를 통해 수행된다.
### CONFIG_MEMORY_HOTPLUG
* 이 옵션은 CONFIG_ARCH_DISCARD_MEMBLOCK에 종속적이다.
* ON  : memblock은 계속 메모리에 존재한다.
* OFF : memblock은 제거(DISCARD)되며 부팅 이후에 사용할수 없다.


## 구조체

**memblock_type** structure  

|           Type            |          Name         |                    Description                |  
| :-----------------------: | :-------------------: | :---------------------------------------------|  
| unsigned long             | cnt                   | 사용 하고있는 region 수                       |  
| unsigned long             | max                   | 최대 사용가능한 region 수                     |  
| phys_addr_t               | total_size            | 등록된 모든 영역의 크기를 더한 값             |  
| struct memblock_region*   | regions               | region 구조체 시작                            |  


**memblock_region** structure  

|           Type        |          Name         |                    Description                                |  
| :-------------------: | :-------------------: | :----------------------------------------------------         |  
| phys_addr_t           | base                  | 시작 물리 주소                                                |  
| phys_addr_t           | size                  | 영역 크기                                                     |  
| unsigned long         | flags                 | flag에는 다음과 같이 4개의 매크로 상수를 사용.(비트 조합)     |  
|                       |                       | - 0x00 - MEMBLOCK_NONE : 특이 요청 없는 영역                  |  
|                       |                       | - 0x01 - MEMBLOCK_HOTPLUG : 메모리 핫 플러그 영역            	|  
|                       |                       | - 0x02 - MEMBLOCK_MIRROR : 미러된 영역                       	|  
|                       |                       | - 0x03 - MEMBLOCK_NOMAP : 커널이 직접 매핑하지 않은 영역      |  
| int                   | nid                   | 노드 id (? 무슨 용도 ?)                                       |  


## 함수 인덱스
[should_skip_region()](#should_skip_region())  
[@__next_mem_range()](#__next_mem_range())  
[@__memblock_find_range_bottom_up()](#__memblock_find_range_bottom_up())  
[@memblock_double_array()](#memblock_double_array())  
[@memblock_add_range()](#memblock_add_range())  



## 함수

### should_skip_region()
    특정 region이 주어진 nid, flags에 부합하는지 판단한다.
    부합하지 않으면 특정 region은 skip한다.
        true  : region이 nid, flags에 부합하지 않는다.
        false : region이 nid, flags에 부합한다.
``` c
    static bool should_skip_region(struct memblock_region *m, int nid, int flags)
    {
        int m_nid = memblock_get_region_node(m);

        /* only memory regions are associated with nodes, check it */
㉮      if (nid != NUMA_NO_NODE && nid != m_nid)
            return true;

        /* skip hotpluggable memory regions if needed */
        /* *
㉯      if (movable_node_is_enabled() && memblock_is_hotpluggable(m))
            return true;

        /* if we want mirror memory skip non-mirror memory regions */
㉰      if ((flags & MEMBLOCK_MIRROR) && !memblock_is_mirror(m))
            return true;

        /* skip nomap memory unless we were asked for it explicitly */
㉱      if (!(flags & MEMBLOCK_NOMAP) && memblock_is_nomap(m))
            return true;

        return false;
    }
```
    ㉮  같은 node에 속한 메모리 영역인지 확인한다 (NUMA system)
    ㉯  필요한 경우 핫 플러그 가능 메모리 영역 건너 뛴다.
    ㉰  만약 미러 메모리 영역을 원한다면 미러 영역이 아닌 메모리 영역을 건너 뛴다.
    ㉱  명시적으로 요청하지 않으면 NOMAP 메모리를 건너 뛴다.


### __next_mem_range()
    주어진 조건에 만족하는 memory range를 찾는 유틸리티
``` c
    /**
    * __next_mem_range - next function for for_each_free_mem_range() etc.
    * @idx: pointer to u64 loop variable
    * @nid: node selector, %NUMA_NO_NODE for all nodes
    * @flags: pick from blocks based on memory attributes
    *           메모리 속성을 기반으로 block들에서 선택하는 flag
    * @type_a: pointer to memblock_type from where the range is taken
    *           메모리 범위를 취하는 memblock_type pointer
    * @type_b: pointer to memblock_type which excludes memory from being taken
    *           메모리를 취하지 못하게 하는 memblock_type pointer
    * @out_start: ptr to phys_addr_t for start address of the range, can be %NULL
    * @out_end: ptr to phys_addr_t for end address of the range, can be %NULL
    * @out_nid: ptr to int for nid of the range, can be %NULL
    *
    * Find the first area from *@idx which matches @nid, fill the out
    * parameters, and update *@idx for the next iteration.  The lower 32bit of
    * *@idx contains index into type_a and the upper 32bit indexes the
    * areas before each region in type_b.	For example, if type_b regions
    * look like the following,
    *
    *	0:[0-16), 1:[32-48), 2:[128-130)
    *
    * The upper 32bit indexes the following regions.
    *
    *	0:[0-0), 1:[16-32), 2:[48-128), 3:[130-MAX)
    *
    * As both region arrays are sorted, the function advances the two indices
    * in lockstep and returns each intersection.
    *
    * @idx 부터 @nid와 일치하는 첫번째 영역을 찾고, 파라미터를 채운다. 
    * 다음 반복을 위해 @idx를 갱신한다.
    * @idx의 하위 32비트는 type_a에 대한 색인을 포함하고, 
    * 상위 32비트는 type_b에서 각 영역 이전의 영역을 색인화 합니다.
    *
    * 예를 들어 type_b 영역이 다음과 같은 경우
    *   0:[0-16), 1:[32-48), 2:[128-130)
    * 상위 32비트는 다음 영역을 색인화 합니다.
    *   0:[0-0), 1:[16-32), 2:[48-128), 3:[130-MAX)
    *
    * 두 region 배열이 정렬되면, 이 함수는 lockstep에서 두개의 인덱스를 전진시키고,
    * 각 교차점을 반환 합니다.
    *
    */
    void __init_memblock __next_mem_range(u64 *idx, int nid,
                        enum memblock_flags flags,
                        struct memblock_type *type_a,
                        struct memblock_type *type_b,
                        phys_addr_t *out_start,
                        phys_addr_t *out_end, int *out_nid)
    {
㉮      int idx_a = *idx & 0xffffffff;
        int idx_b = *idx >> 32;

㉯      if (WARN_ONCE(nid == MAX_NUMNODES,
        "Usage of MAX_NUMNODES is deprecated. Use NUMA_NO_NODE instead\n"))
            nid = NUMA_NO_NODE;

㉰      for (; idx_a < type_a->cnt; idx_a++) {
            struct memblock_region *m = &type_a->regions[idx_a];

㉱          phys_addr_t m_start = m->base;
            phys_addr_t m_end = m->base + m->size;
            int	    m_nid = memblock_get_region_node(m);

㉲          if (should_skip_region(m, nid, flags))
                continue;

㉳          if (!type_b) {
                if (out_start)
                    *out_start = m_start;
                if (out_end)
                    *out_end = m_end;
                if (out_nid)
                    *out_nid = m_nid;
                idx_a++;
                *idx = (u32)idx_a | (u64)idx_b << 32;
                return;
            }

            /* scan areas before each reservation */
㉴          for (; idx_b < type_b->cnt + 1; idx_b++) {
                struct memblock_region *r;
                phys_addr_t r_start;
                phys_addr_t r_end;

㉵              r = &type_b->regions[idx_b];
                r_start = idx_b ? r[-1].base + r[-1].size : 0;
                r_end = idx_b < type_b->cnt ?
                    r->base : PHYS_ADDR_MAX;

                /*
                * if idx_b advanced past idx_a,
                * break out to advance idx_a
                * idx_b가 idx_a를 지나서 진행된 경우, idx_a를 진행하도록 분류한다.
                */
㉶              if (r_start >= m_end)
                    break;
                /* if the two regions intersect, we're done */
                if (m_start < r_end) {
㉷                   if (out_start)
                        *out_start =
                            max(m_start, r_start);
                    if (out_end)
                        *out_end = min(m_end, r_end);
                    if (out_nid)
                        *out_nid = m_nid;
                    /*
                    * The region which ends first is
                    * advanced for the next iteration.
                    * 먼저 끝나는 영역은 다음반복을 위해 진행된다.
                    */
㉸                  if (m_end <= r_end)
                        idx_a++;
                    else
                        idx_b++;
                    *idx = (u32)idx_a | (u64)idx_b << 32;
                    return;
                }
            }
        }

        /* signal end of iteration */
        *idx = ULLONG_MAX;
    }
```
    ㉮  주어진 64bit index를 type_a, type_b 용 index로 분리한다.
        * type_a index : 하위 32bit (메모리를 취득하고자 하는 type)
        * type_b index : 상위 32bit (메모리 취득을 제한하는 type)
    ㉯  node로 구성된 메모리를 찾지 않을때 변경된 flag로 재 지정 한다.
    ㉰  주어진 idx부터 type에 할당된 region을 검색한다.
    ㉱  idx에 해당하는 region의 정보를 취득한다.
    ㉲  현재 region이 주어진 nid, flags에 맞는지 확인한다.
        맞지 않으면 다음 region으로 이동한다.
    ㉳  메모리 검색을 제한하는 type_b가 설정되어 있지 않은 경우, 검색을 종료한다.
        현재 region의 정보를 caller에게 전달하고, 그 정보들은 아래와 같다.
            *out_start, *out_end, *out_nid, *idx
    ㉴  메모리 검색을 제한하는지 판단하기 위해 type_b의 region을 순회한다.
        ?? 조건은(type_b->cnt+1) 일까 ??
    ㉵  idx_b의 index에 해당하는 제한영역이 아닌 허용영역의 크기를 계산한다.
        ![.](https://github.com/iamroot16a/study/wiki/image/memblock_next_mem_range_1.png)  
    ㉶  계산된 허용영역의 크기가 검색된 type_a의 영역의 끝보다 크면 더이상 진행의미가 없다. 
    ㉷  계산된 허용영역과 검색된 type_a의 영역이 overlap 되고, overlap된 영역의 크기를 계산한다.
    ㉸  overlap된 두 영역의 끝이 포한된(먼저 끝나는) 쪽은 다음 검색시 다음 그다음 region부터 시작한다. 


### clamp()
``` c
    /**
    * clamp - return a value clamped to a given range with strict typechecking
    * @val: current value
    * @lo: lowest allowable value
    * @hi: highest allowable value
    *
    * This macro does strict typechecking of @lo/@hi to make sure they are of the
    * same type as @val.  See the unnecessary pointer comparisons.
    */
    #define clamp(val, lo, hi) min((typeof(val))max(val, lo), hi)
```
    주어진 val 값과 범위(lo, hi)를 비교하여 범위의 값을 리턴한다.
        val <  [lo <= hi] : return lo
        [lo <= val <= hi] : return val
        [lo <= hi]  < val : return hi

### __memblock_find_range_bottom_up()
``` c
    /**
    * __memblock_find_range_bottom_up - find free area utility in bottom-up
    *
    * @start: start of candidate range
    * @end: end of candidate range, can be %MEMBLOCK_ALLOC_ANYWHERE or
    *       %MEMBLOCK_ALLOC_ACCESSIBLE
    * @size: size of free area to find
    * @align: alignment of free area to find
    * @nid: nid of the free area to find, %NUMA_NO_NODE for any node
    * @flags: pick from blocks based on memory attributes
    *
    * Utility called from memblock_find_in_range_node(), find free area bottom-up.
    *
    * 아래에서 위로 free area을 찾는 유틸리티
    *
    * Return:
    * Found address on success, 0 on failure.
    */
    static phys_addr_t __init_memblock
    __memblock_find_range_bottom_up(phys_addr_t start, phys_addr_t end,
                    phys_addr_t size, phys_addr_t align, int nid,
                    enum memblock_flags flags)
    {
        phys_addr_t this_start, this_end, cand;
        u64 i;

㉮      for_each_free_mem_range(i, nid, flags, &this_start, &this_end, NULL) {
㉯          this_start = clamp(this_start, start, end);
            this_end = clamp(this_end, start, end);

㉰          cand = round_up(this_start, align);
㉱          if (cand < this_end && this_end - cand >= size)
                return cand;
        }

        return 0;
    }
```
    ㉮  memblock.memory에서 memblock.reserved과 겹치지 않는 영역을 검색한다.
         검색 조건은 주어진 조건 nid, flags에 부합하는 영역이다.
    ㉯  검색된 this_start, this_end가 범위 (start, end)에 clamped(고정) 시킨다.
        만약 value값이 범위 밖의 값이 존재 하면 value 값과 가까운 start or end 값으로 교체 된다.
    ㉰  this_start 값을 align에 맞도록 round_up을 한다.
        실제 시작주소보다 크거나 같은 값을 갖는다. ( cand >= this_start )
    ㉱  align에 맞춘 this_stat, this_end가 요청한 크기를 포함하면 검색을 종료한다.


### memblock_double_array()
``` c
    /**
    * memblock_double_array - double the size of the memblock regions array
    * @type: memblock type of the regions array being doubled
    * @new_area_start: starting address of memory range to avoid overlap with
    * @new_area_size: size of memory range to avoid overlap with
    *
    * Double the size of the @type regions array. If memblock is being used to
    * allocate memory for a new reserved regions array and there is a previously
    * allocated memory range [@new_area_start, @new_area_start + @new_area_size]
    * waiting to be reserved, ensure the memory used by the new array does
    * not overlap.
    *
    * @type regions 배열의 크기를 두배로 만든다.
    *
    * 만약 memblock을 사용하여 새로운 reserved region 배열에 메모리를 할당하였고 예약 대기중인
    * 이전에 할당된 메모리 범위 [@new_area_start, @new_area_start + @new_area_size]가 있는 경우,
    * 새로운 배열에 의해 사용하는 메모리가 overlap 되지 않도록 해야 한다. 
    *
    * Return:
    * 0 on success, -1 on failure.
    */
    static int __init_memblock memblock_double_array(struct memblock_type *type,
                            phys_addr_t new_area_start,
                            phys_addr_t new_area_size)
    {
        struct memblock_region *new_array, *old_array;
        phys_addr_t old_alloc_size, new_alloc_size;
        phys_addr_t old_size, new_size, addr, new_end;
        int use_slab = slab_is_available();
        int *in_slab;

        /* We don't allow resizing until we know about the reserved regions
        * of memory that aren't suitable for allocation
        *
        * 할당에 적합하지 않은 예약 된 메모리 영역에 대해 알 때까지 크기 조정을 허용하지 않는다.
        */
㉮      if (!memblock_can_resize)
            return -1;

        /* Calculate new doubled size */
㉯      old_size = type->max * sizeof(struct memblock_region);
        new_size = old_size << 1;

        /*
        * We need to allocated new one align to PAGE_SIZE,
        *   so we can free them completely later.
        */
㉰      old_alloc_size = PAGE_ALIGN(old_size);
        new_alloc_size = PAGE_ALIGN(new_size);

        /* Retrieve the slab flag */
㉱      if (type == &memblock.memory)
            in_slab = &memblock_memory_in_slab;
        else
            in_slab = &memblock_reserved_in_slab;

        /* Try to find some space for it */
㉲      if (use_slab) {
            new_array = kmalloc(new_size, GFP_KERNEL);
            addr = new_array ? __pa(new_array) : 0;
        } else {
            /* only exclude range when trying to double reserved.regions */
            if (type != &memblock.reserved)
                new_area_start = new_area_size = 0;

            addr = memblock_find_in_range(new_area_start + new_area_size,
                            memblock.current_limit,
                            new_alloc_size, PAGE_SIZE);
            if (!addr && new_area_size)
                addr = memblock_find_in_range(0,
                    min(new_area_start, memblock.current_limit),
                    new_alloc_size, PAGE_SIZE);

            new_array = addr ? __va(addr) : NULL;
        }
        if (!addr) {
            pr_err("memblock: Failed to double %s array from %ld to %ld entries !\n",
                type->name, type->max, type->max * 2);
            return -1;
        }

        new_end = addr + new_size - 1;
        memblock_dbg("memblock: %s is doubled to %ld at [%pa-%pa]",
                type->name, type->max * 2, &addr, &new_end);

        /*
        * Found space, we now need to move the array over before we add the
        * reserved region since it may be our reserved array itself that is
        * full.
        */
        memcpy(new_array, type->regions, old_size);
        memset(new_array + type->max, 0, old_size);
        old_array = type->regions;
        type->regions = new_array;
        type->max <<= 1;

        /* Free old array. We needn't free it if the array is the static one */
        if (*in_slab)
            kfree(old_array);
        else if (old_array != memblock_memory_init_regions &&
            old_array != memblock_reserved_init_regions)
            memblock_free(__pa(old_array), old_alloc_size);

        /*
        * Reserve the new array if that comes from the memblock.  Otherwise, we
        * needn't do it
        */
        if (!use_slab)
            BUG_ON(memblock_reserve(addr, new_alloc_size));

        /* Update slab flag */
        *in_slab = use_slab;

        return 0;
    }
```
    ㉮  할당에 적합하지 않은 예약 된 메모리 영역에 대해 알 때까지 크기 조정을 허용하지 않는다.
    ㉯  type에 대한 새로운 region에 대한 크기를 구한다.
        * 기존 크기에 2배로( << 1 ) 계산한다.
    ㉰  할당크기는 PAGE_SIZE에 ALIGN을 맞춘다.
        * 이것은 PAGE_SIZE 단위로 메모리를 allocation or free 하기 위함이다.
    ㉱  type이 memory type인지 reserved type인지 확인하고 현재 type이 slab 할당자를 이용하는지 flag를 가져온다.
    ㉲  새로운 공간을 확보한다.
        * slab 할당자를 사용하는 경우
            kmalloc() 할당자를 이용하여 새로운 공간을 확보한다.
        * memblock 할당자를 사용하는 경우



### memblock_add_range()
```  c
mm/memblock.c

    /**
    * memblock_add_range - add new memblock region
    * @type: memblock type to add new region into
    * @base: base address of the new region
    * @size: size of the new region
    * @nid: nid of the new region
    * @flags: flags of the new region
    *
    * Add new memblock region [@base, @base + @size) into @type.  The new region
    * is allowed to overlap with existing ones - overlaps don't affect already
    * existing regions.  @type is guaranteed to be minimal (all neighbouring
    * compatible regions are merged) after the addition.
    *
    * 새로운 memblock region [@base, @base + @size)을 @type에 추가한다.
    * 새 영역은 기존 영역과 겹칠 수 있습니다. - 겹침은 기존 영역에 영향을 미치지 않는다.
    * 추가 후 @type은 최소화됩니다 (모든 인접 호환 영역이 병합 됨)
    *
    * Return:
    * 0 on success, -errno on failure.

    */
    int __init_memblock memblock_add_range(struct memblock_type*    type,
                                           phys_addr_t              base,
                                           phys_addr_t              size,
                                           int                      nid,
                                           enum memblock_flags      flags)
    {
    	bool insert = false;
    	phys_addr_t obase = base;
    	phys_addr_t end = base + memblock_cap_size(base, &size);
    	int idx, nr_new;
    	struct memblock_region *rgn;

    	if (!size)
    		return 0;

    	/* special case for empty array */
㉮    	if (type->regions[0].size == 0)
    	{
    		WARN_ON(type->cnt != 1 || type->total_size);
    		type->regions[0].base = base;
    		type->regions[0].size = size;
    		type->regions[0].flags = flags;
    		memblock_set_region_node(&type->regions[0], nid);
    		type->total_size = size;
    		return 0;
    	}
    	
    repeat:
㉯    	/*
    	 * The following is executed twice.  Once with %false @insert and
    	 * then with %true.  The first counts the number of regions needed
    	 * to accommodate the new area.  The second actually inserts them.
    	 */
    	base = obase;
    	nr_new = 0;

    	for_each_memblock_type(idx, type, rgn)
    	{
    		phys_addr_t rbase = rgn->base;
    		phys_addr_t rend = rbase + rgn->size;

㉰    		if (rbase >= end)
    			break;
㉱    		if (rend <= base)
    			continue;
    		/*
    		 * @rgn overlaps.  If it separates the lower part of new
    		 * area, insert that portion.
    		 */
㉲    		if (rbase > base)
    		{
    #ifdef CONFIG_HAVE_MEMBLOCK_NODE_MAP
    			WARN_ON(nid != memblock_get_region_node(rgn));
    #endif
    			WARN_ON(flags != rgn->flags);
    			nr_new++;
    			if (insert)
    				memblock_insert_region(type, idx++, base,
    						       rbase - base, nid,
    						       flags);
    		}
    		/* area below @rend is dealt with, forget about it */
㉳    		base = min(rend, end);
    	}

    	/* insert the remaining portion */
㉴    	if (base < end)
    	{
    		nr_new++;
    		if (insert)
    			memblock_insert_region(type, idx, base, end - base,
    					       nid, flags);
    	}

    	if (!nr_new)
    		return 0;

    	/*
    	 * If this was the first round, resize array and repeat for actual
    	 * insertions; otherwise, merge and return.
    	 */
    	if (!insert)
    	{
㉵    		while (type->cnt + nr_new > type->max)
    			if (memblock_double_array(type, obase, size) < 0)
    				return -ENOMEM;
    		insert = true;
    		goto repeat;
    	}
    	else
    	{
㉶   		memblock_merge_regions(type);
    		return 0;
    	}
    }
```  
    ㉮  type에 처음 region을 추가하며, region 설정을 완료하고 성공(0) 처리한다.
    ㉯  이 영역 부터는 2번 수행된다.
        1st: insert(false) - new area 수용하는데 필요한 region의 수(nr_new)를 센다.
        2nd: insert(true ) - 실제 new area를 추가한다.
    ㉰  new area가 기존 region보다 앞에 위치할 경우 (case 1) 루프를 종료한다.  
    ㉱  new area가 기존 region보다 뒤에 위치할 경우 (case 2) 다음 region을 비교한다.  

![1](https://github.com/iamroot16a/study/wiki/image/memblock_add_range_1.png)  

    ㉲  new area와 기존 region이 overlab 되는 경우 (case 3) 이다.  
        이때 new area는 overlab 되는 영역을 제외하고 추가 된다.  
        ㉳에서 base값이 새로 갱신되지만 다음 region은 현재 region 보다 주소가 크게된다.  
        [case 4]의 경우는 다음 영역이 겹치지 않으면 루프를 종료하게 된다.  
        만약 영역이 겹치게 되면 ㉲의 처리를 다시 한다.  

![2](https://github.com/iamroot16a/study/wiki/image/memblock_add_range_2.png)  

    ㉴  이 경우는 [Case 1, Case 2, Case 4]과 같은 경우로 new area가 추가된다.  

![3](https://github.com/iamroot16a/study/wiki/image/memblock_add_range_3.png)  

    ㉵  1st round 종료  
        * type에 region이 추가 가능한지 판단한다.  
            * 공간이 부족하면 memblock_double_array()로 type의 region을 더 확보한다.  
        * 2nd round로 repeate 부터 다시 시작한다.  
            * 이때 실제로 region이 type에 추가된다.  
    ㉶  2nd round 종료  
        * memblock_merge_regions()로 병합한다.
        * 추가를 종료한다.


