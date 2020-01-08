Welcome to the LogicalQuestion wiki!
## 1. Find largest number in array?

### Program Java :
```
public class Main
{
    public int findLargeNumber(int[] array)
    {
        int largestNumber=array[0]; // take first number is large
        
        for(int i=1;i<array.length;i++)
        {
            if(largestNumber<array[i])
            {
                largestNumber=array[i]; // if next Int variable is large than replace with largestNumber variable
            }
        }
        return largestNumber;
    }
    
	public static void main(String[] args) {

		int[] array={2,2,4,1,5,63,12,45,77};
		Main main=new Main();
		System.out.println("Your largest number is: "+main.findLargeNumber(array));
	}
}
```

### Program Python 👍 

```
class FindLargestNumber:

    def findLargestNumber(self, lst1):
        large = lst1[0]
        for index in range(0, 5):
            if large < lst1[index]:
                large = lst1[index]

        return large


lst = [12, 13, 24, 44, 22, 55]
find = FindLargestNumber()
print('Largest Number is: ', find.findLargestNumber(lst))
```
### Program Kotlin 👍 
```
fun main() {
    	var array=intArrayOf(3,4,2,52,131)
        var large=0
		array.forEachIndexed{
            index,element ->
            if(large < array[index])
            {
                large=array[index]
            }
        }
        print("Largest Number is : ${large}'")
    }
```
### Program Swift 👍 
```
class FindLargestNumber
{

    func FindLargeNumber()
    {
        let array = [23,23,21,56,24];
var large=0;
for index in 0..<array.count
{
  if(large<array[index])
  {
    large=array[index];
  }
}
 print("Find Large Number: \(large)");
}
}
var findLargestNumber=FindLargestNumber()
hello.FindLargeNumber()
```

# 2. find second largest number in array?  <br>
## Algorithm -  <br>
1) Initialize two variables first and second to INT_MIN as, <br>
   first = second = INT_MIN <br>
2) Start traversing the array, <br>
   a) If the current element in array say arr[i] is greater <br>
      than first. Then update first and second as, <br>
      second = first <br>
      first = arr[i] <br>
   b) If the current element is in between first and second, <br>
      then update second to store the value of current variable as <br>
      second = arr[i] <br>
3) Return the value stored in second. <br>
 <br>

## Programs

### Java

```
        int[] array={23,28,26,43,27,22};
        int largestNumber=0;
        int secondLargestNumber=0;
        for(int i=0;i<array.length;i++)
        {
            
            if(largestNumber<array[i])
            {
                secondLargestNumber=largestNumber;
                largestNumber=array[i];
            }else if(secondLargestNumber<array[i])
            {
                secondLargestNumber=array[i];
            }
        }
        System.out.print("Second Largest Number is: "+secondLargestNumber);
```

### Python
```
class SecondLargestNumbers(object):
    def secondLargestNumber(self, lst):
        largestNumber = 0
        secondLargestNumber = 0
        for index in range(0,len(lst)):
            if largestNumber < lst[index]:
                secondLargestNumber = largestNumber
                largestNumber = lst[index]
            elif secondLargestNumber < lst[index]:
                secondLargestNumber = lst[index]

        return secondLargestNumber


lst = [23, 42, 42, 14, 32, 53, 22]
secondLargestNumber = SecondLargestNumbers()
print('Second Largest Number is :', secondLargestNumber.secondLargestNumber(lst))

```
# Kotlin
```
   var array=intArrayOf(3,4,2,52,131)
        var largestNumber=0
        var secondLargestNumber=0
        array.forEachIndexed { index, i ->
            if(largestNumber<array[index])
            {
                secondLargestNumber = largestNumber
                largestNumber = array[index]
            }else if(secondLargestNumber<array[index])
            {
                secondLargestNumber=array[i]
            }
        }

        print("Second Largest Number is : ${secondLargestNumber}")
```
# Swift
```
let array=[21,32,33,22,45,21,55]
var largestNumber=0
var secondLargestNumber=0
for index in 0..<array.count
{
    if largestNumber < array[index]
    {
        secondLargestNumber=largestNumber
        largestNumber=array[index]
    }else if(secondLargestNumber<array[index])
    {
        secondLargestNumber=array[index]
    }
    
}
print("Second Largest Nunber is \(secondLargestNumber)")
```

# 3. find the third largest?

# Program - Python
```
arr = [1, 2, 3, 4, 5, 1, 5, 22, 55]
largestNumber = 0
secondLargestNumber = 0
thirdLargestNumber = 0


def findThirdLargestNumber():
    global largestNumber
    global secondLargestNumber
    global thirdLargestNumber
    for i in arr:
        if largestNumber < i:
            thirdLargestNumber = secondLargestNumber
            secondLargestNumber = largestNumber
            largestNumber = i
        elif secondLargestNumber < i:
            thirdLargestNumber = secondLargestNumber
            secondLargestNumber = i
        elif thirdLargestNumber < i:
            thirdLargestNumber = i

    print('Largest Number: ', largestNumber)
    print('Second Largest Number: ', secondLargestNumber)
    print('Third Largest Number', thirdLargestNumber)


findThirdLargestNumber()
```
4. reverse string given
```
string = list("Hello world")


def reverseString():
    global string
    length = len(string) - 1
    midLength = int(len(string) / 2)
    for i in range(0, midLength):
        temp = string[i]
        string[i] = string[length]
        string[length] = temp
        length = length - 1

    print(string)


reverseString()
```
5. Example
a[5]={1,2,3,4,5}
b[100]=[]
Print o/p b[]= {1,2,3,4,5,......,1,2,3,4,5}

```
import numpy

arr = [1, 2, 3, 4, 5]
arrs = numpy.zeros(9)


def printValue():
    j = 0
    global arrs
    for i in range(0, 9):
        if j < len(arr):
            arrs[i] = arr[j]
            j = j + 1
        else:
            j = 0
            arrs[i] = arr[j]
            j=j+1

    print(arrs)


printValue()
```
5. difference between 
String a="b"
String a=new String("b")

6. How to remove duplicate value from millions of record?
7. How to find two value of array is summed is equal to 8
a[]={1,2,3,5,7} ex 1+7=8
7. How to reverse String?
8. How to remove duplicate value from string?
9. there are one drum and two buckets and one bucket of 3 ltr and another is of 4 ltr and you have to fill drum of 5 ltr in minimum attempt?