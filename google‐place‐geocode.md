# Google Place Geocode

- [Google Maps 웹 서비스용 클라이언트 라이브러리](https://developers.google.com/maps/documentation/places/web-service/client-library)
- [Geocoding API](https://developers.google.com/maps/documentation/geocoding/overview)
- [Java Client for Google Maps Services](https://github.com/googlemaps/google-maps-services-java)

## Find location using google autocomplete api

- [Place Autocomplete](https://developers.google.com/maps/documentation/places/web-service/autocomplete)

```sh
https://maps.googleapis.com/maps/api/place/autocomplete/json
[Query] 
key: [API_KEY]
input: [SEARCH_KEYWORD]
language: ko_KR
```

## How to get place details from place_id?

- [Place ID](https://developers.google.com/maps/documentation/places/web-service/place-id)

```sh
https://maps.googleapis.com/maps/api/place/details/json
[Query] 
key: [API_KEY]
place_id: [PLACE_ID]
language: ko_KR
```

## How to get place details from LatLng.

- [Reverse Geocoding](https://developers.google.com/maps/documentation/geocoding/requests-reverse-geocoding)

```sh
https://maps.googleapis.com/maps/api/place/details/json
[Query] 
key: [API_KEY]
latlng: [Lat,Lng]
language: ko_KR
```