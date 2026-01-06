# To-check-for-leap-year

year=int(input("Enter the year:"))

if(year%4)==0:
    if(year%100)==0:
        if(year%400)==0:
            print("It is a leap year")
        else:
            print("Not a leap year")
    else:
        print("It is a leap year")
else:
    print("Not a leap year")



Output-

Enter the year:2028
It is a leap year
