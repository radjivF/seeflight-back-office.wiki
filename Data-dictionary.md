##user Object
```	
        "user": {
		"name": "Object: type(string)",
		"firstname": "Object: type(string)",
		"mail": "Object: type(string)",
		"oldResearch": ["Object : type(research)"],
		"favoris":["Object: type(city)"]
	}
```
##airport Object
```
	"airport":{
		"country":"Object: type(country)",
		"city":"Object: type(city)",
		"adresse":""
	}
```
##city Object
```
	"city":{
		"country":"Object: type(country)",
		"airport":["Object: type(airport)"]
	}
```
##Country Object
```
	"country":{
		"city":"Object: type(city)"
	}
```
##Research Object 
```
	"research":{
		"startCountry":"Object: type(country)",
		"startAirport":["Object: type(airport)"],
		"startCity":["Object: type(city)"],
		"arrivalCountry":"Object: type(country)",
		"arrivalAirport":["Object: type(airport)"],
		"arrivalCity":["Object: type(city)"]
	}
```
##Fly Object
```
	"fly":{
		"airplane": "Object: type(airplane)",
		"startAirport":["Object: type(airport)"],
		"arrivalAirport":["Object: type(airport)"],
		"arrivalCity":["Object: type(city)"],
		"startDate":["Object: type(date)"],
		"arrivalDate":["Object: type(date)"]
	}
```
##Airplane Object
```
	"airplane":{
		"name":"Object: type(string)",
		"company":"Object: type(string)"
		
	}
```