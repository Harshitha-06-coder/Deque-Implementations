class Solution {
    public static void pb(ArrayDeque<Integer> dq, int x) {
        //  code here
           dq.offerLast(x);
    }

    public static void ppb(ArrayDeque<Integer> dq) {

       if(!dq.isEmpty()) 
            dq.removeLast(); 
        //  code here
    }

        
    public static int front_dq(ArrayDeque<Integer> dq) {
          if(dq.isEmpty()) 
            return -1;
    
         return dq.peek();//  code here
    }
        

    public static void pf(ArrayDeque<Integer> dq, int x) {
       dq.offerFirst(x); //  code here
    }
}
