# cyber-security-tast6
Strong Password and Evaluate its Strength
The Password Meter
Test Your Password	Minimum Requirements
Password:	
Minimum 8 characters in length
Contains 3/4 of the following items:
- Uppercase Letters
- Lowercase Letters
- Numbers
- Symbols
Hide:	
Score:	
0% 
Complexity:	
Too Short
Additions	Type	Rate	Count	Bonus
 
Number of Characters	Flat	+(n*4)	
0
0
 
Uppercase Letters	Cond/Incr	+((len-n)*2)	
0
0
 
Lowercase Letters	Cond/Incr	+((len-n)*2)	
0
0
 
Numbers	Cond	+(n*4)	
0
0
 
Symbols	Flat	+(n*6)	
0
0
 
Middle Numbers or Symbols	Flat	+(n*2)	
0
0
 
Requirements	Flat	+(n*2)	
0
0
Deductions
 
Letters Only	Flat	-n	
0
0
 
Numbers Only	Flat	-n	
0
0
 
Repeat Characters (Case Insensitive)	Comp	-	
0
0
 
Consecutive Uppercase Letters	Flat	-(n*2)	
0
0
 
Consecutive Lowercase Letters	Flat	-(n*2)	
0
0
 
Consecutive Numbers	Flat	-(n*2)	
0
0
 
Sequential Letters (3+)	Flat	-(n*3)	
0
0
 
Sequential Numbers (3+)	Flat	-(n*3)	
0
0
 
Sequential Symbols (3+)	Flat	-(n*3)	
0
0
