Pay attention on the following codes area;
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