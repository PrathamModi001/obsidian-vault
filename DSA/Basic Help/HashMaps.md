
## Frequency/Count

```
map<int,int> mpp;

for(int i=0; i<nums.size(); i++){
	mpp[nums[i]]++;
}
```

## Index Marking for each num in nums

```
map<int,int> mpp;
for(int i=0; i<nums.size(); i++){
	mpp[nums[i]] = i;
}
```
{10, 20, 30} -> nums

{{10, 0}, {20, 1}, {30, 2}} -> mpp

