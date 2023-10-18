Welcome to the -TIL wiki!
package edu;

public class 연습용 {
public static void main(String[] args) {
	
	// 3장 제어문
	
	
	//주석  

	//ctrl + Shilt + c 그리고 ctrl + / 으로 범위를 지정해 주석을 만들 수 있다
	
	//System.out.println("사과");
//	System.out.println("바나나");
//	System.out.println("딸기");
	
/*	System.out.println("포도");
	System.out.println("샤인머스켓");*/
	
	 
	
	// 조건문

	//60점 이상이면 "합격" 아니면 " 불합격" 출력 
/*	int score = 90;
		String result = "";
	
	if(score >= 60) {
		result = "합격";
	}	else {
		result = "불합격";
	}
	System.out.println(result);
	*/
	// 점수에 따른 학점 등급
	 
	int score = 90;
	char grade;
	
	if(score >= 90) {
		grade = 'A';}
	else if(score >= 80) {
		grade = 'B';}
	else if(score >= 70) {
		grade = 'C';}
	else if(score >= 60) { 
		grade = 'D';}
	else {
		grade = 'F';}
	
	System.out.println(grade);
	
	
	// switch ~ case        switch case  문이 보기 더 깔끔하게 만들어지는것 같다.
	int a = 12;
	int b = 2;
	
	char op = '+';
	
	switch(op) {
	case '+':
		System.out.println(a + b); break;    //실행 흐름에서 결과에서 값이 나오면 break 걸어 나머지 실행없이 나오는 것
	case '-':
		System.out.println(a - b); break;
	case '*':
		System.out.println(a * b); break;
	case '/':
		System.out.println(a / b); break;
	}
		
	//반복문
		
	//for문 (제어 변수 선언 및 초기화 ; 조건식 ; 증감식){실행문}
		
	for(int i = 0; i < 10; i++) {
		System.out.println(i);
	}
	System.out.println("OK");
	
	//while문
	int x = 0;                       //제어 변수 선언 및 초기화
	while(x < 10) {                  // 조건식
		System.out.println(x);       // 실행문
		x++;                         // 증감식
	}
	
	//do~while문
	//for 문
	for(int i = 10; i < 10; i++) {
		System.out.println("for OK");
	//while 문
	int j = 0;
	while(j < 10) {
		System.out.println("while OK");
		j++;
	}
	// do~ while 문
	int k = 10;
	do {
		System.out.println("do-while OK");
		k++;
	} while(k < 10);
		
	}
	}
	
	}
}