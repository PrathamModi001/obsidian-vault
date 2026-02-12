![[Pasted image 20240702122101.jpg]]![[Pasted image 20240702122108.jpg]]

## Solution
```cpp
class Solution {
public:
    int majorityElement(vector<int>& nums) {
        int n = nums.size();
        int el = nums[0];
        int count = 1;

// Iterate 1 time to see possible majElem
        for(int i=1; i<n; i++){
            if(count == 0){
                el = nums[i];
                count++;
            } else if (nums[i] == el){
                count++;
            } else count--;
        }
// Actually check if that majElem is >n/2 or not
        int checkCount = 0;
        for(int i=0; i<n; i++){
            if(nums[i] == el){
                checkCount++;
            }
        }
        if(checkCount > n/2){
            return el;
        } else return -1;
    }
};
```