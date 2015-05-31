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
 CitySchema = new Schema({
	name: {
		type: String,
		default: '',
		required: 'Please fill City name',
		trim: true
	},
	created: {
		type: Date,
		default: Date.now
	},
	country:{
		type:[{ type: Schema.Types.ObjectId, ref: 'Country'}]
	},
	airport:{
		type:[{ type: Schema.Types.ObjectId, ref: 'Airport'}]
	},
});
```
##country Object
```
CountrySchema = new Schema({
	name: {
		type: String,
		default: '',
		required: 'Please fill Country name',
		trim: true
	},
	created: {
		type: Date,
		default: Date.now
	},
	city:{
		type:[{ type: Schema.Types.ObjectId, ref: 'City'}]
	},
});
```
##research Object 
```
ResearchSchema = new Schema({
	name: {
		type: String,
		default: '',
		required: 'Please fill Research name',
		trim: true
	},
	created: {
		type: Date,
		default: Date.now
	},
	user: {
		type: Schema.ObjectId,
		ref: 'User'
	},
	startAirport: {
		type: Schema.ObjectId,
		ref: 'Airport'
	},
	arrivalAirport: {
		type: Schema.ObjectId,
		ref: 'Airport'
	}
});
```
##fly Object
```
FlySchema = new Schema({
	name: {
		type: String,
		default: '',
		required: 'Please fill Fly name',
		trim: true
	},
	created: {
		type: Date,
		default: Date.now
	},
	airplane:{
		type:{ type: Schema.Types.ObjectId, ref: 'Airplane'}
	},
	startAirport:{
		type:{ type: Schema.Types.ObjectId, ref: 'Airport'},
	},
	startCity:{
		type:{ type: Schema.Types.ObjectId, ref: 'City'}
	},
	arrivalAirport:{
		type:[{ type: Schema.Types.ObjectId, ref: 'Airport'}]
	},
	arrivalCity:{
		type:{ type: Schema.Types.ObjectId, ref: 'City'}
	},
	startDate:{
		type: Date
	},
	arrivalDate:{
		type: Date
	}
});
```
##airplane Object
```
AirplaneSchema = new Schema({
	name: {
		type: String,
		default: '',
		required: 'Please fill Airplane name',
		trim: true
	},
	created: {
		type: Date,
		default: Date.now
	},
	company: {
		type: String,
		default: '',
		required: 'Please fill Airplane name',
		trim: true
	}
});
```