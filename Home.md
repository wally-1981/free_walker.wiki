### REST API Specification
#### PlatformService @Path("/service/platform")
PlatformService provides fundamental data management service. The data managed by this service include data for agency, city, province, country, hotel, traffic, resort, etc.
***
###### @Path("/introspection/")
Retrieve all introspection for all services, including PlatformService, ItineraryService as well as ProductService.
***
###### @Path("/tags/top/{n}/")
TBD
***
###### @Path("/agencies/")
TBD
***
###### @Path("/agencies/{agencyId}/")
TBD
***
###### @Path("/agencies/{agencyId}/locations/send/{locationId}/")
TBD
***
###### @Path("/agencies/{agencyId}/locations/send/{locationId}/")
TBD
***
###### @Path("/agencies/{agencyId}/locations/recv/{locationId}/")
TBD
***
###### @Path("/agencies/{agencyId}/locations/recv/{locationId}/")
TBD
***
###### @Path("/agencies/{agencyId}/locations/")
TBD
***
###### @Path("/agencies/{agencyId}/")
TBD
***
@Path("/countries/{countryId}/")
@Path("/countries/")
@Path("/cities/{cityId}/")
@Path("/cities/")
@Path("/resorts/{resortId}/")
@Path("/resorts/")
@Path("/hotels/{hotelId}/")
@Path("/hotels/")
@Path("/flights/{flightId}/")
@Path("/trains/{trainId}/")
***
#### ItineraryService @Path("/service/itinerary")
ItineraryService provides XXX.
***
#### ProductService @Path("/service/product")
ProductService provides XXX.