# Lab-7
TASK 1 : C++ program to Print Table of any Number. 
The concept of generating table of any number is multiply particular number from 1 to 10.
SOL : 
#code here
#include <iostream>
using namespace std;
int main () { 
    int n1,i;
    cout<< "Enter a number"<<endl;
    cin>>n1,i;
    // loop
    for (i=1 ; i<=10 ; i++ )
    cout<<n1<<"*"<<i<<"="<<n1*i<<endl;
     return 0;
}
TASK 2 : Find any power of any number using for loop. Get input number and power from user. 
SOL: 
# code here
#include <iostream>
using namespace std;
int main () {
    int result=1;
    int base, exponent,i;
    cout<< "Enter base number"<<endl;
    cin>>base;
    cout<< "Enter exponent number"<<endl;
    cin>>exponent;
    // loop
    for (i=1; i<=exponent; i++) {
        result=result*base;
    } 
    cout<< "result"<<"base"<<"^"<<"exponent"<<"="<<result<<endl; 
    return 0;
    }
TASK 3:Program to Generate Factorial a Certain Number
Factorial of any number is the product of an integer and all the integers below it for example factorial of 4 is 4! = 4 * 3 * 2 * 1 = 24 . 
# code here
#include <iostream>
using namespace std;
int main (){
    int num,i; 
    int factorial=1;
    cout<<"Enter a number"<<endl;
    cin>>num;
    //loop
    for(int i=1;i<=num; i++){
        factorial*=i; }
    cout<<"The factorial of"<<num<<"is"<<factorial<<endl;
    return 0;
    }
TASK 4 :what is the output of this code.
#include<iostream>
using namespace std;
int main()
{
    int fun=5;
    cout<<"C++ for loop ";
    int x = 5;
    for(x=0;x<=fun;x++) {
        cout<<x<<" ";
    }
    return 0;
}
# output here
or loop 0 1 2 3 4 5
TASK 5 : 
# code here
#include<iostream>
using namespace std;
int main() {
    float caloriesperminute =3.6;
    float caloriesburnt;
    //loop
    int i;
    for(i=5; i<=30; i+=5) {
        caloriesburnt=i*caloriesperminute;
        cout<<i<<" "<<caloriesburnt<<endl; }
    return 0;
}
TASK 6:
# code here
#include<iostream>
using namespace std;
int main() {
    float N;
    float Hn=0;
    float i;
    cout<<" enter a number "<<endl;
    cin>>N;
    //loop
    for(i=1; i<=N; i++) {
        Hn=Hn+(1/i);
        cout<<Hn;}
    cout<<"The harmonic series is: "<<Hn<<endl;
    return 0;
}























