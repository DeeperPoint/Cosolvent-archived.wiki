## Ingesting Data from Users

Users in many(most) situations that Cosolvent is designed to serve will contain many individuals that are computer naive or disinterested. 
To make it easy to onboard registerd members and allow them to participate, I see Cosolvent as using a mobile device (aka phone) to handle most of the day-to-day user interaction. 

### Mobile App Development

David recommends the following service. It has a free plan and it automagically codes (and submits?) to both the Apple Store and Google Play Store simultaneously:  [Expo Mobile App Development Tool](https://expo.dev). We might be able to use a generic Cosolvent version for the app for initial use, but eventually I envisage that anyone adopting Cosolvent will want to rebrand the app to fit their application.

Initially, I envisage the mobile app doing minimal functions: register, login, and upload assets. The assets would include giving the phone the ability to take (optionally geo-located) photos of their activities or environment that might contribute to their online profile. At least at first, more extensive interaction would occur at their web browser.

### Pre-processiong Language of Uploaded Materials

Users may reside in many different countries and speak a variety of native languages. Accordingly, their business documents could be written in various languages. Once the documents are ingested, we would like to handle all of their business in English and this means that we will need a translation service that goes into action whenever a digital asset is submitted. It should detect the source language and translate it as well as possible to English. 

I am hoping that we can use one of the emerging open source, translation-oriented LLMs for this purpose. We could use an NLP service (e.g., Google Translate), but it would be an ongoing cost. If an open-source LLM could do the job (even for a reduced list of languages), that would fit the Cosolvent situation better. We will have to experiment.

### Processing Images to Extract Metadata

Some images will contain useful metadata (e.g., EXIF) that could optionally be included in the user profile. I am not sure how useful that will be in practice and it should probably be a secondary priority, but it is worth thinking about and it might be implementable if we find an open source LLM that is really good at this function.

It would be an even further reach to look for an LLM that could extract descriptive metadata from images. We would have to think about whether/how to use it, but advances may open up opportunities.

### Descriptive Metadata Extraction

Another design idea considers the possibility that we can use an LLM to mine the curated industry context documents to extract variables that would be generally useful for the Cosolvent application's intended use. If that is possible, we would still need some way to give the user tools to see and correct that metadata. Again, this is an area for exploration and experimentation.

### Policy driven Asset Storage

In many applications I can imagine, users will be concerned that their personal data not be visible to other users and that it not be commingled and confused with information about other users. The simplest starting point for this is to place all assets for a given user into a one folder and tie that to the user's ID metadata. I suppose the same thing could be done functionally with tagging, but the potential for errors from misapplication of tags scares me.

