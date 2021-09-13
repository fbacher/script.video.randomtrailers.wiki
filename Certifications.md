A movie's certification (aka rating) is a designation indicating the suitability of a motion picture's content to a particular audience. Typically each country has one or more government or industry entities responsible for reviewing and assigning certifications to films.

One complication is that the concept of certification has evolved over time. For a decent history see: https://en.wikipedia.org/wiki/Motion_Picture_Association_film_rating_system. In the United States, until the 60's there was only one certification "Passed"/"Approved". Over time certifications have been added, removed, renamed and/or redefined. In addition, some old movies have been re-certified with a modern designation.

This is a long way of saying that each film can have multiple certifications:
* Each country can have one or more certification systems
* To understand the certification you have to know when it was assigned
* Films can be re-certified
* Different versions (cuts) of a film may exist with significantly different certifications, this is particularly true when a film is released in different countries

TMDb only supports the current certification designations, while IMDB more or less supports older designations as well. TMDb is aware of the problem and will hopefully add more support later, but for now, almost all old movies have an "unknown" certification on TMDb because it can't be represented in their system.

### Defining Certifications for a Country
Random Trailers defines certifications in xml files located in resources/certifications. Each file is <country_code>.xml. Definitions for "us" and "gb" exist and serve as examples for defining more. 

### Notes
Internally, Random Trailers translates all certifications to "appropriate age". This allows filtering across different certification systems (countries). This is imperfect, but reasonable.

There are mistakes in the databases, such as TMDb. This means that an age-inappropriate film my pass your filter. Please update the TMDb entry.

