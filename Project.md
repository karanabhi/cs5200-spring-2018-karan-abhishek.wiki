Welcome to the cs5200-spring-2018-karan-abhishek wiki!

This application provides a Healthcare portal that enables users to get their healthcare queries answered in real-time. 

-- Problem Statement:
   - For millions of people, accessing quick, easy and reliable healing touch is missing. There is still a gap between 
     accessing health issues, finding doctors and learning new ways to live a healthier life.

-- Proposed Solution:
   - This application is meant to bridge such gaps. With few clicks, one can take control of an emergency situation. Be it 
     homemade remedy or contacting a personal doctor.
   - Check and validate the issues and symptoms related to a body part.
   - Get an easy access to nearest hospitals, pharmacy, doctors and other healthcare units from your place.
   - Read about bleeding edge solution for the cure of general symptoms in a small blog post by doctors.
   - Provide real-time diagnostics for non-emergency situations.
   - Track and get visual/graphical information about your mind and body.

-- Domain Objects:
   - Locations: These include nearest pharmacy, hospital, doctors and other healthcare units.
   - Blog: A microblog where the doctors could post new and old homemade remedies. Few in-house diagnostics for certain 
           symptoms.
   - Symptoms: These are the list of symptoms that a person can associate with themselves in case of emergency. It has 
               issues, short description, and a probable cure.
   - Diagnostics: These include probable cure based on certain symptom and issues.

-- Human Users:
   - Doctor: A user who can have easy access to symptoms and diagnostics for his/her personal reference. Create and update 
             blog posts for other users. 
   - Patient: A person who can get real-time diagnostics, symptoms checked and visual historical healthcare graphs. Can 
              follow a doctor for a customized personal feed.
   - Admin: A user who has a total right over the data that comes in and goes out. Can even update and delete records if 
            necessary. These records can be of other users or domain objects.
   - Annonymous: A user who can quickly check his/her symptoms and have access to nearest healthcare unit. Can read 
                 doctor's blog posts as well.

-- API:
   - Apimedic:
         - Home Page- http://apimedic.com
         - Category: Medical
         - Architectural Style: REST
         - End Point: https://public-api.priaid.ch
         - Description: The Symptom Checker API allows developers to integrate the symptom checker functionalities 
                        into their applications, allowing users to find out what possible diseases they might have. The 
                        integrated application also directs users to more medical information and shows them the right 
                        doctor for further clarifications. This is a modular programming interface, which offers the 
                        symptom checker functionalities for the main program.
         - Usage: This API will give real-time symptoms, issues, and diagnostics for a disease. 

   - Healthgraphic:
         - Home Page: https://developer.healthgraphic.com/doc/
         - Category: Healthcare
         - Architectural Style: REST
         - End Point: https://api.healthgraphic.com
         - Description: The Healthgraphic API allows developers to retrieve text and video content about medical 
                        conditions, medications, surgeries, and other health concepts for use in their own applications or 
                        platforms. The API's read-only search and discovery functions connect developers with 
                        Healthgraphic's medical knowledge graph. This API is REST-based and uses HTTP response codes to 
                        indicate errors.
         - Usage: This API will give medications and conditions aspects of a symptom for a disease.

    - Google Places API:
         - Home Page: https://developers.google.com/places/
         - Category: Location/ Places
         - Architectural Style: REST
         - End Point: https://maps.googleapis.com/maps/api/js
         - Description: Get data from the same database used by Google Maps. Places features more than 100 million 
                        businesses and points of interest that are updated frequently through owner-verified listings and 
                        user-moderated contributions.
          - Usage: This API will be used to get nearest doctors, hospitals, pharmacy and other healthcare units.