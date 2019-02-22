# Location

Uses: Location represents information about a vehicle's location. 

Source: Location.go
```
struct {
    ID int64 "json:\"id\""
    TrackerID string "json:\"tracker_id\""
    Latitude float64 "json:\"latitude\""
    Longitude float64 "json:\"longitude\""
    Heading float64 "json:\"heading\""
    Speed float64 "json:\"speed\""
    Time Time "json:\"time\""
    Created Time "json:\"created\""
    VehicleID *int64 "json:\"vehicle_id\""
    RouteID *int64 "json:\"route_id\""
}
```

# LocationService

Uses: Manage location instances

Source: Location.go
```
interface {
    CreateLocation(location *Location) error
    DeleteLocationsBefore(before Time) (int, error)
    LatestLocation(vehicleID int64) (*Location, error)
    LocationsSince(vehicleID int64, since Time) ([]*Location, error)
}
```
# Message

Uses: Message represents a message displayed to users.

Source: message.go
```
struct {
    Message string "json:\"message\""
    Enabled bool "json:\"enabled\""
    Created Time "json:\"created\""
    Updated Time "json:\"updated\""
}
```

# MessageService

Uses: MessageService is an interface for interacting with Messages.

Source: message.go
```
interface {
    Message() (*Message, error)
    SetMessage(message *Message) error
}
```
