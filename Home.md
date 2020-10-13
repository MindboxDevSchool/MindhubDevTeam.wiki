![Картинка здохла](https://i.ibb.co/Yhr058d/photo-2020-10-13-22-34-18.jpg)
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
	?? Customisations - ISet<Type>

Event
	Id - Guid
	TrackerId - Guid
	Title - string
	CreationDate - DateTime

CustomEventData
	EventId - Guid
	
	EventPhoto
		Photo - byte[]
	EventScale
		Value - decimal
	EventRating
		Rating - int
	EventGeotag
		Latitude - decimal
		Longitude - decimal

Fact
	-
```