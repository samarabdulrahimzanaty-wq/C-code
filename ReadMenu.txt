#pragma once
#include<iostream>
using namespace std;
namespace MyEnum {
	enum enDaysInWeek{Sunday=1,Monday,Tuesday,Wednesday,thursday,friday,Saturday};
	enum enMonth{January=1,February,March,April,May,June,July,August,September,October,November,December};
	enum enColor{Red=1,Green,Yellow,Orange,Blue,Black,White,Brown,Prink,Purple};
}

namespace PrintMenu {
	string Tab(int Num) {
		string t = "";
		for (int i = 1; i <= Num; i++) {
			t = t + "\t";
		}
		return t;
	}
	void PrintDaysMenu() {
		cout << Tab(2)<<"------------------------\n";
		cout <<Tab(2)<< "---------DaY Menu-------\n";
		cout << Tab(2) << "------------------------\n";
		cout << Tab(2) << "(1) Sunday\n";
		cout << Tab(2) << "(2)  Monday\n";
		cout << Tab(2) << "(3) Tuesday\n";
		cout << Tab(2) << "(4) Wednesday\n";
		cout << Tab(2) << "(5) thursday\n";
		cout << Tab(2) << "(6) friday\n";
		cout << Tab(2) << "(7) Saturday\n";
		cout <<Tab(2)<< "------------------------\n";


	}
	void PrintMonthMenu() {
		cout << Tab(2) << "------------------------\n";
		cout << Tab(2) << "-------Month Menu-------\n";
		cout << Tab(2) << "------------------------\n";
		cout << Tab(2) << "(1) January\n";
		cout << Tab(2) << "(2) February\n";
		cout << Tab(2) << "(3) March\n";
		cout << Tab(2) << "(4) April\n";
		cout << Tab(2) << "(5) May\n";
		cout << Tab(2) << "(6) June\n";
		cout << Tab(2) << "(7) July\n";
		cout << Tab(2) << "(8) August\n";
		cout << Tab(2) << "(9) September\n";
		cout << Tab(2) << "(10) October\n";
		cout << Tab(2) << "(11) November\n";
		cout << Tab(2) << "(12) December\n";
		cout << Tab(2) << "------------------------\n";
	}
	void PrintColorMenu() {
		cout << Tab(2) << "------------------------\n";
		cout << Tab(2) << "-------Color Menu-------\n";
		cout << Tab(2) << "------------------------\n";
		cout << Tab(2) << "(1) Red\n";
		cout << Tab(2) << "(2) Green\n";
		cout << Tab(2) << "(3) Yellow\n";
		cout << Tab(2) << "(4) Orange\n";
		cout << Tab(2) << "(5) Blue\n";
		cout << Tab(2) << "(6) Black\n";
		cout << Tab(2) << "(7) White\n";
		cout << Tab(2) << "(8) Brown\n";
		cout << Tab(2) << "(9) Prink\n";
		cout << Tab(2) << "(10) Purple\n";	
		cout << Tab(2) << "------------------------\n";
	}
}
namespace ReadEnums {
	using namespace MyEnum;
	int ReadNumInRange(int From, int To, string Message) {
		int Num;
		do {
			cout << Message << endl;
			cin >> Num;
		} while (Num<From || Num>To);
		return Num;
	}
	enDaysInWeek ReadDay() {	
		return (enDaysInWeek)ReadNumInRange(1,7,"Enter Number Day From 1 to 7 : ");
	}
	
	enMonth ReadMonth() {
		
		
		return (enMonth)ReadNumInRange(1,12,"Enter Number Month From 1 to 12 : ");
	}
	enColor ReadColor() {
		
		return (enColor)ReadNumInRange(1,10,"Enter Number Color From 1 To 10 : ");
	}
}
namespace GetElements {
	using namespace MyEnum;
	using namespace ReadEnums;

	string Getday(enDaysInWeek day) {
		switch (day)
		{

		case MyEnum::Sunday:
			return "Sunday";
		case MyEnum::Monday:
			return"Monday";
		case MyEnum::Tuesday:
			return "Tuesday";
		case MyEnum::Wednesday:
			return "Wednesday";
		case MyEnum::thursday:
			return "thursday";
		case MyEnum::friday:
			return "friday";
		case MyEnum::Saturday:
			return "Saturday";
		default:
			return "Not Found";
		}
	}
	string GetMonth(enMonth month) {
		switch (month)
		{
		case MyEnum::January:
			return "January";
		case MyEnum::February:
			return "February";
		case MyEnum::March:
			return "March";
		case MyEnum::April:
			return "April";
		case MyEnum::May:
			return "May";
		case MyEnum::June:
			return "June";
		case MyEnum::July:
			return "July";
		case MyEnum::August:
			return "August";
		case MyEnum::September:
			return "September";
		case MyEnum::October:
			return "October";
		case MyEnum::November:
			return "November";
		case MyEnum::December:
			return "December";
		default:
			return "Not Found";
		}
	}
	string GetColor(enColor color) {
		switch (color)
		{
		case MyEnum::Red:
			return "red";
		case MyEnum::Green:
			return "Green";
		case MyEnum::Yellow:
			return "Yellow";
		case MyEnum::Orange:
			return "Orange";
		case MyEnum::Blue:
			return "Blue";
		case MyEnum::Black:
			return "Black";
		case MyEnum::White:
			return "White";
		case MyEnum::Brown:
			return "Brown";
		case MyEnum::Prink:
			return "Pink";
		case MyEnum::Purple:
			return "Purple";
		default:
			return "Not Found";
		}
	}
}
