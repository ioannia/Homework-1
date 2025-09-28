#Part One 
#Info 
house_price= float(input('What is the price of your dream home in Lyon?'))
down_payment= house_price * 0.25
annual_salary= float(input('What is your annual income?'))
savings_rate= float(input('What percent of your income will you save?'))
annual_return= 0.04
monthly_salary = annual_salary / 12 
monthly_savings = monthly_salary * savings_rate

#Function
def months_to_save(down_payment, annual_return):
    current_savings = 0
    months = 0

 #While loop to continue the function
    while current_savings < down_payment:  
        current_savings += monthly_savings
        current_savings += current_savings * (annual_return / 12)
        months += 1
    return months

months = months_to_save(down_payment, annual_return)
print(f"It will take {months} months to save for the down payment.")



#Part Two
#Info
house_price= float(input('What is the price of your dream home in Lyon?'))
down_payment= house_price * 0.25
annual_salary= float(input('What is your annual income?'))
savings_rate= float(input('What percent of your income will you save?'))
annual_return= 0.04
monthly_salary= annual_salary / 12
monthly_savings= monthly_salary * savings_rate
semi_annual_raise= float(input('What percent increase do you get in your pay bi-annually?'))

#Function
def months_to_save(down_payment, semi_annual_raise): 
    current_savings= 0
    months= 0

#Adds raise
    if months % 6 == 0: 
        annual_salary * (1 + semi_annual_raise)
        
 #While loop to continue the function
    while current_savings < down_payment:
        current_savings += monthly_savings
        current_savings += current_savings * (annual_return / 12)
        months += 1
    return months

months = months_to_save(down_payment, semi_annual_raise)
print(f"It will take {months} months to save for the down payment.")



#Part Three
#Info
annual_salary= float(input('What is your annual income?'))
semi_annual_raise= 0.07
annual_return = 0.04
monthly_salary= annual_salary / 12
monthly_savings= monthly_salary * savings_rate

#Function
def save_in_36(savings_rate, annual_salary, semi_annual_raise):
    current_savings = 0.0
    for month in range(36):
        current_savings += current_savings * monthly_savings
        if (month + 1) % 6 == 0:
            annual_salary *= (1 + semi_annual_raise)

    return current_savings


house_price = 1000000
down_payment = house_price * 0.25
epsilon = 100  # within 100 euros

low = 0.0 #none
high = 1.0 #all
steps = 0
possible = True
savings_rate = (high + low) / 2.0
#Bisection
while True:
    steps += 1
    savings = save_in_36(savings_rate, annual_salary, semi_annual_raise)
    
    if abs(savings - down_payment) <= epsilon:
        break
    if savings < down_payment:
        low = savings_rate
    else:
        high = savings_rate
    
    savings_rate = (high + low) / 2.0
    
    if steps > 100: 
        possible = False
        break

if possible:
    print(f"The best savings rate is {savings_rate:.4f}")
    print(f"It took {steps} of bisection searching")
else:
    print("It is not possible to save the down payment in 36 months.")