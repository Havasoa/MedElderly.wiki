# Medicine
## Medicine
* name : str
* description : str
* used_for : sickness

## Prescription
* patient : Patient
* medicine : Medicine
* time_to_take : datetime

## PrescriptionList
* patient : Patient
* medicines : Medicine()

***
# Person
## Person
* first_name : str
* last_name : str
### Behaviour
* __str__(self)

## Elderly : Person
* prescriptions : PrescriptionList
### Behaviour
* take_medicine(self, medicine)

## Staff : Person
* username : str
* password : str
### Behaviour
* __str__(self)

## Nurse : Staff
* medicines : Medicine{medicine, amount}
### Behaviour
* give_medicine (self, medicine, Elderly)
* retrieve_medicine (self, medicine)
