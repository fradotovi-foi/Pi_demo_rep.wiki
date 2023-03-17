# Ovo je naslov najviše razine
Općeniti opis onog što  stranica opisuje 
## Prvi naslov 2.razine 
Ovo je jedan od sastavljenih dijelova stranice
### Naslov 3.razine 
Neki običan tekst u tom naslovu
#### Naslov 4.razine
Četvrta razine naslova
#### 2.Naslov 4.razine
2 Naslov koji sadrži 4.razinu
***
### Opcije su:
* Prva opcija
* Druga opcija
* Treca opcija
***
### Koraci za ovaj zadatak su: 
1. Napraviti analizu zadatka
     - Napraviti **detaljan izvještaj** kako naš **sustav** trenutno izgleda.
2. Nakon analize zadatka izraditi model sustava
     - Napraviti **model** `sustava` koji na vizualan način prikazuje **trenutno stanje sustava**.
***
_Isječak programskog koda_: 
```
try
            {
                PostgreSqlConnector postgreSql = new PostgreSqlConnector();

                List<Employee> AllEmployees = postgreSql.GetAll_Employees();

                Employee employee = new Employee();

                foreach (var emp in AllEmployees)
                {
                    if (emp.FirstName + " " + emp.LastName == this.comboBoxEmployees.Text)
                    {
                        employee = emp;
                    }
                }


                Paycheck paycheck = new Paycheck();

                paycheck.Employee = employee;

                paycheck.PaymentDate = DateTime.Parse(this.textBoxPaymentDate.Text);

                paycheck.Total_hours = int.Parse(this.textBoxTotalHours.Text);

                paycheck.Total_overtime_hours = int.Parse(this.textBoxTotalOvertime.Text);

                paycheck.Total_sick_leave_days = int.Parse(this.textBoxTotal_sick_days.Text);

                paycheck.Total_vacation_days = int.Parse(this.textBoxTotalVacationdays.Text);

                paycheck.Date_From = this.dateTimePickerFrom.Value;

                paycheck.Date_To = this.dateTimePicker_To.Value;

                paycheck.Gross_salary = decimal.Parse(this.textBoxGrossSalary.Text);

                paycheck.Contributions = decimal.Parse(this.textBoxContributions.Text);

                paycheck.Net_Salary = decimal.Parse(this.textBoxNetSalary.Text);


                PostgreSqlConnector sqlConnector = new PostgreSqlConnector();

                sqlConnector.InsertPaycheck(paycheck);

                this.Close();
            }
            catch (Exception)
            {

                MessageBox.Show("Employee already got salary for this month!","Salary notification:)");
            }
```
***
## TESTNA TABLICA
marka automobila|godina proizvodnje|snaga|najveća brzina
-|-|-|-|
Hyunadi Accent|2002|98 kw|165 km/h 
Peugeot 407|2006|110 kw| 190km/h
***

[![Koala](https://user-images.githubusercontent.com/126497575/222920385-dabc9086-7d1c-4053-8bb5-fcd3542bdddb.png)](https://cdn.britannica.com/26/162626-050-3534626F/Koala.jpg)


[![Login_CleanTracker](https://user-images.githubusercontent.com/126497575/225978541-12d72808-df92-46eb-8ea5-9f4667c3c346.png)]






