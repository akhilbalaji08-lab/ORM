# Ex02 Django ORM Web Application
# Date:20.11.2026
# AIM
To develop a Django application to store and retrieve data from a Swiggy/Zomato database using Object Relational Mapping(ORM).

# DESIGN STEPS
## STEP 1:
Clone the problem from GitHub

## STEP 2:
Create a new app in Django project

## STEP 3:
Enter the code for admin.py and models.py

## STEP 4:
Execute Django admin and create details for 10 Orders

# PROGRAM
```
models.py

from django.db import models
class Order (models.Model):
    ID_NO = models.BigAutoField(primary_key=True)
    NAME = models.CharField(max_length=20)
    NUMBER_OF_ORDERS = models.IntegerField(blank=True)
    DATE_OF_DELIVERY = models.DateField(blank=True)
    PHONE_NO = models.IntegerField(null=True,default=0)
    ADDRESS = models.CharField(max_length=30,default="NA")
    NAME_OF_THE_AGENT = models.CharField(max_length=30,default="NA")

admin.py

from django.contrib import admin
from .models import Order

class OrderAdmin(admin.ModelAdmin):
    list_display = ("ID_NO","NAME","NUMBER_OF_ORDERS","DATE_OF_DELIVERY","PHONE_NO","ADDRESS","NAME_OF_THE_AGENT")
admin.site.register(Order,OrderAdmin)

```
# OUTPUT
![alt text](<Screenshot 2026-12-09 144549.png>)

# RESULT
Thus the program for creating a database using ORM hass been executed successfully
