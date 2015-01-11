### REST API Specification
####PlatformService@Path("/service/platform")

<b>PlatformService</b> provides fundamental data management capabilities. The
data managed by this service include data for agency, city, hotel, traffic,
resort, etc. The API consumers can add agency, associate agency locations for
sending or receiving tourists, retrive hotel or resort, etc. Typically, this
service will be consumed by the user interface for system administration.

This service supports consuming and producing data in below listed MIME type:
<ul>
<li>application/json
</ul>
***
###### @GET
###### @Path("/introspection/")
Retrieve introspection data for all services, including PlatformService,
ItineraryService as well as ProductService.

The introspection data include key, static value as well as payload
sample for consumer references.
***
###### @GET
###### @Path("/tags/top/{n}/")
Retrieve the top n most popular tags for travel proposals and products.
***
###### @POST
###### @Path("/agencies/")
<b>POST</b>

Add agency given in the post body. Specify the query parameter
<i>batch=true</i> to add multiple agencies.
***
###### @GET
###### @Path("/agencies/{agencyId}/")
Retrieve the agency given with the agency identifier.
***
###### @GET
###### @Path("/agencies/{agencyId}/locations/send/{locationId}/")
TBD
***
###### @GET
###### @Path("/agencies/{agencyId}/locations/send/{locationId}/")
TBD
***
###### @GET
###### @Path("/agencies/{agencyId}/locations/recv/{locationId}/")
TBD
***
###### @GET
###### @Path("/agencies/{agencyId}/locations/recv/{locationId}/")
TBD
***
###### @GET
###### @Path("/agencies/{agencyId}/locations/")
TBD
***
###### @DELETE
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