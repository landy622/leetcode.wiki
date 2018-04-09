Pay attention on the following codes area;
Traverse a linkedlist //遍历整个链表
    
    while (head != null){
       head = head.next; // make sure have the statement added to avoid a endless loop.
    }
     //or use for loop
     for (listNode node = head; node != null; node = node.next){
     }


#1: Two Sum
   class Solution{
	public int[] twoSum(int[] nums, int target){
		
	HashMap<Integer,Integer> map = new HashMap<>();
	int[] res = new int[] {-1，-1};
	if (nums.length == 0 || nums == null)	{
	return res;
	}
	map.put(nums[i],i);
#26: remove duplicates from sorted Array；
     int start = 1;
     if (nums[i] != nums[i-1]) {
            nums[start] = nums[i];
            start++;            
           }

#54 Spiral Matrix
     //need to new a list to save the results
     List<Integer> list = new ArrayList<Integer>();//注意此处ArrayList<Integer>()；否则list里的值无法转为Integer;
     
     //Pay attention on the last two "if"; need to verify the rowbegin <= rowend and colbegin <= colend;
     if ( rowbegin <= rowend) {
            for ( int i = colend; i >= colbegin; i--)
            list.add(matrix[rowend][i]);
        }
        rowend--;
            //向上走
            if ( colbegin <= colend) {
            for ( int i = rowend; i >= rowbegin; i--){
                list.add (matrix[i][colbegin]);
            }
        }
            colbegin++;