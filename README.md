# Ex02 Django ORM Web Application
## Date: 12/10/2026

## AIM
To develop a Django Application to store and retrieve data from a Vehicle Service Database platform using Object Relational Mapping(ORM).

## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Detect changes and create migration files that describe how to modify the database schema

### STEP 5:
Execute the migration files and update the database schema to match your Django models

### STEP 6:
Create a superuser with full access rights to all models and data through the admin interface.

### STEP 7:
Apply the migration files of the created app to the database

### STEP 8:
Execute Django admin using localhost and create details for 10 entries

## PROGRAM
# --- 1. models.py ---
from django.db import models
from django.contrib import admin

class VehicleService(models.Model):
    service_id = models.CharField(max_length=10, primary_key=True)
    vehicle_number = models.CharField(max_length=15)
    owner_name = models.CharField(max_length=50)
    vehicle_model = models.CharField(max_length=50)
    service_type = models.CharField(max_length=50)
    service_date = models.DateField()
    service_cost = models.DecimalField(max_digits=8, decimal_places=2)

    def __str__(self):
        return f"{self.service_id} - {self.vehicle_number}"

class VehicleServiceAdmin(admin.ModelAdmin):
    list_display = (
        'service_id', 
        'vehicle_number', 
        'owner_name', 
        'vehicle_model', 
        'service_type', 
        'service_date', 
        'service_cost'
    )


# --- 2. admin.py ---
from django.contrib import admin
from .models import VehicleService, VehicleServiceAdmin

admin.site.register(VehicleService, VehicleServiceAdmin)


# --- 3. settings.py (Add app name to INSTALLED_APPS) ---
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'serviceapp',
]

## OUTPUT

<img width="1452" height="766" alt="Screenshot 2026-12-19 132722" src="https://github.com/user-attachments/assets/721cfbec-aacc-4847-98eb-53d2b84d057a" />


## RESULT
Thus the program for creating vehicle service Database using ORM hss been executed successfully.
