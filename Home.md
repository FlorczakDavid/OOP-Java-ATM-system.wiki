# Welcome to the OOP-Java-ATM-system wiki!
Design and implement a more or less simple ATM with an object-oriented approach, implemented in Java.  
### Summary:
1. [Detailed textual use cases](#Detailed-textual-use-cases)
2. [CRC cards](#CRC-cards)
3. [UML class diagram](#UML-class-diagram)
## Detailed textual use cases
### Validate PIN code
Description:  
`Help the customer unlock their card`
 
Actors:
* <ins>Customer</ins>  

Preconditions:  
* Card (Pin) not unlocked

Base case with steps:  
1. Enter Pin code

Extensions:  
* Entered code is false (Retry)
***
### Withdraw
Description:  
`Help the customer choose amount`
 
Actors:
* <ins>Customer</ins>
* Bank  

Preconditions:  
* Authenticated
* Minimal amount of cash available in the ATM

Base case with steps:  
1. Choose Withdraw
2. Enter desired Amount
3. Confirm
4. Physically retrieve the money

Extensions:  
* Choose €40 fast withdraw option from the begining (skip step 1 and 2)
* Amount of cash left in the ATM lower than requested amount
* Bank has refused the withdrawal
* Requested ammount isn't valid (ex: €42, < €20)
* Nothing is entered
* ATM's cash provider is jammed
* The Bank isn't available
* Lost connection with the Bank as the cash provider got jammed (Can't tell the bank that the transaction didn't finish)
* Choose displayed amount (20, 40, 60, 80, 100, 150, 200, 300)
***
### Request balance
Description:  
`Help  customer to know their balance`
 
Actors:
* <ins>Customer</ins>  
* Bank  

Preconditions:  
* Authenticated
* Enough paper in the ATM 

Base case with steps:  
1. Choose Balance
2. Choose print or display

Extensions:  
* The Bank isn't available
* Receit jammed in the ATM

## CRC cards
<table>
  <tr>
    <th colspan="2">ATM</th>
  </tr>
  <tr>
    <td colspan="2">The machine itself</td>
  </tr>
  <tr>
    <td width="200px">- Check available cash<br>- Check available paper<br>- Verify jamed cash</td>
    <td width="200px">- Card<br>- Operation<br>- EventManager</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">Card</th>
  </tr>
  <tr>
    <td colspan="2">Identifies the account</td>
  </tr>
  <tr>
    <td width="200px">Validate the password<br>Unlock itself</td>
    <td width="200px"></td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">Operation</th>
  </tr>
  <tr>
    <td colspan="2">Interracts with the bank's infomations</td>
  </tr>
  <tr>
    <td width="200px">- Validate and Withdraw cash<br>- Request balance</td>
    <td width="200px">- BankData</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">EventManager</th>
  </tr>
  <tr>
    <td colspan="2">Manages communication with the Bank's data</td>
  </tr>
  <tr>
    <td width="200px">- Sends updates to the Bank</td>
    <td width="200px">- BankData</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">BankData</th>
  </tr>
  <tr>
    <td colspan="2">Provides answers from the bank</td>
  </tr>
  <tr>
    <td width="200px">- Verify balance<br>- Get account informations</td>
    <td width="200px"></td>
  </tr>
</table>

## UML class diagram


