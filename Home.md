## Given an array of integers heights representing the histogram's bar height where the width of each bar is 1, return the area of the largest ## rectangle in the histogram.
### Example 1:


Input: heights = [2,1,5,6,2,3]
Output: 10
Explanation: The above is a histogram where width of each bar is 1.
The largest rectangle is shown in the red area, which has an area = 10 units.

### Example 2:


Input: heights = [2,4]
Output: 4
 

Constraints:

1 <= heights.length <= 105
0 <= heights[i] <= 104


## CODE: 
class Solution {
public:
    int largestRectangleArea(vector<int>& arr) {
 int res=0;
 int n = arr.size();
    int ps[n],ns[n];
    if(n == 1 )
    return arr[0] ;
    
    stack <int> s;
    s.push(0);
    for(int i=1;i<n;i++){
        while(s.empty()==false && arr[s.top()]>=arr[i])
        s.pop();
        int pse=s.empty()?-1:s.top();
        ps[i]=pse;
        s.push(i);
    }
    
    while(s.empty()==false){
        s.pop();
    }
    
    s.push(n-1);
    for(int i=n-2;i>0;i--){
        while(s.empty()==false && arr[s.top()]>=arr[i])
            s.pop();
        int nse=s.empty()?n:s.top();
        ns[i]=nse;
        s.push(i);
    }
    
    for(int i=0;i<n;i++){
        int curr=arr[i];
        curr+=(i-ps[i]-1)*arr[i];
        curr+=(ns[i]-i-1)*arr[i];
        res=max(res,curr);
    }
    return res;
    }

};

