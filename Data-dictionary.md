##user Object
```	
 UserSchema = new Schema({
	firstName: {
		type: String,
		trim: true,
		default: '',
		validate: [validateLocalStrategyProperty, 'Please fill in your first name']
	},
	lastName: {
		type: String,
		trim: true,
		default: '',
		validate: [validateLocalStrategyProperty, 'Please fill in your last name']
	},
	displayName: {
		type: String,
		trim: true
	},
	email: {
		type: String,
		trim: true,
		default: '',
		validate: [validateLocalStrategyProperty, 'Please fill in your email'],
		match: [/.+\@.+\..+/, 'Please fill a valid email address']
	},
	username: {
		type: String,
		unique: 'testing error message',
		required: 'Please fill in a username',
		trim: true
	},
	password: {
		type: String,
		default: '',
		validate: [validateLocalStrategyPassword, 'Password should be longer']
	},
	salt: {
		type: String
	},
	provider: {
		type: String,
		required: 'Provider is required'
	},
	providerData: {},
	additionalProvidersData: {},
	roles: {
		type: [{
			type: String,
			enum: ['user', 'admin']
		}],
		default: ['user']
	},
	updated: {
		type: Date
	},
	created: {
		type: Date,
		default: Date.now
	},
	/* For reset password */
	resetPasswordToken: {
		type: String
	},
	resetPasswordExpires: {
		type: Date
	},
	oldResearch:{
		type:[{ type: Schema.Types.ObjectId, ref: 'Research'}]
	},
	favoris:{
		type:[{ type: Schema.Types.ObjectId, ref: 'City'}]
	}
});
```
##airport Object
```
AirportSchema = new Schema({
	name: {
		type: String,
		default: '',
		required: 'Please fill Airport name',
		trim: true
	},
	created: {
		type: Date,
		default: Date.now
	},
	city: {
		type:{ type: Schema.Types.ObjectId, ref: 'City'}
	},
	country: {
		type:{ type: Schema.Types.ObjectId, ref: 'Country'}
	},
	idAirport: {
		type: String,
		required: 'Please fill Airport id'
	}
});
```
##city Object
```
	"city":{
		"country":"Object: type(country)",
		"airport":["Object: type(airport)"]
	}
```
##country Object
```
	"country":[
		"city":"Object: type(city)"
	]
```
##research Object 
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
##fly Object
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
##airplane Object
```
	"airplane":{
		"name":"Object: type(string)",
		"company":"Object: type(string)"
		
	}
```