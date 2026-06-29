# Interface

interface IOperations{
     int add(int a,int b);
}
class ClsOperations1 implements IOperations{
       public int add(int a, int b){
              return a + b;
    }
}
class ClsOperations2 implements IOperations{
       public int add(int a, int b){
              return a*a + b*b;
    }
}
public class InterfaceDemo{
   public static void main(String[] args){
        IOperations ref;
        ClsOperations1 obj1 = new ClsOperations1();
        ClsOperations2 obj2 = new ClsOperations2();
         
        ref=obj1;
        System.out.println(ref.add(2,3));
        ref=obj2;
        System.out.println(ref.add(2,3));
    }
}
