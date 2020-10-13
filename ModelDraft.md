```
User
	Id - Guid
	PasswordHash - string
	Username - string
	CreationDate - DateTime
	License - License

License
	Type - Enum
	ExpiryDate - DateTime
	
Tracker
	Id - Guid
	OwnerId - Guid
	CreationDate - DateTime
	??Customisations - ISet<Type>

Event
	Id - Guid
	TrackerId - Guid
	Title - string
	CreationDate - DateTime

CustomEventData
	EventId - Guid
	
	Photo
		Photo - byte[]
	Scale
		Scale - decimal
	Rating
		Rating - int
	Geotag
		Latitude - decimal
		Longitude - decimal

Fact
	-
```