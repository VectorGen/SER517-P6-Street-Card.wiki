## Step 1: Clone GitHub repo
```
git clone https://github.com/VectorGen/SER517-P6-Street-Card.git
```

## Step 2: Create .env files in the ./backend and ./frontend directories
```  
./backend/.env
SECRET_KEY=os.urandom(24)
DB_USER=postgres
DB_PASSWORD=postgres
DB_HOST=db
DB_PORT=5432
DB_NAME=streetcard2
DJANGO_EMAIL_USR=<your email>
DJANGO_EMAIL_PWD=<your password>

./frontend/.env
REACT_APP_KEY=<your Google Maps Javascript API Key>
REACT_APP_IP=http://localhost:8000/
```

## Step 3:  Run _docker-compose_
```
docker-compose up
```

## Step 4: create _streetcard2_ database
- Open bash the db container by running this command in your shell.
```
docker exec -it db /bin/bash
```
- Run these commands
```
psql postgres -U postgres
create database streetcard2;
```


## Step 5: Migrate Django models and create the _adminuser_
- Open bash in the backend container by running this command in your shell.
```
docker exec -it backend /bin/bash
```
- Run user create commands
```
python3 manage.py makemigrations
python3 manage.py migrate
python3 manage.py shell
from django.contrib.auth.models import User
user = User.objects.create_user('adminuser', 'lennon@thebeatles.com', 'admin')
user.last_name = 'Lennon'
user.is_superuser='True'
user.first_name='john'
user.is_staff='True'
user.save()
```

## Step 6: Add auth_groups to database
- Open bash the db container by running this command in your shell.
```
docker exec -it db /bin/bash
```
- Run these commands (omit the first line if already in psql)
```
psql postgres -U postgres
\c streetcard2
insert into auth_group values(1,'admin');
insert into auth_group values(2,'caseworker');
insert into auth_group values(3,'greeter');
insert into auth_group values(4,'service_provider');
insert into auth_group values(5,'client');
insert into auth_group values(6,'nurse');
insert into auth_group values(7,'treating_physician');
insert into auth_group values(8,'psychiatrist');
insert into auth_group values(9,'intakeWorker');
insert into auth_user_groups values(1,1,1);
insert into "StreetCardServices_usernameandidmapping" values('adminuser',1);
insert into "StreetCardServices_socialworker" values(1,'admin','1265 E Drive', 'OTH', 1, 'N/A');
```