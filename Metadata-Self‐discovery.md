
One of the challenges in trying to build an open source solution is the fact that the metadata associated with each user will (tentatively) fall into one of three categories:

1. User ID registration and ID metadata
2. User policy metadata (where profiles and uploaded assets may be used and for what purpose).
3. Descriptive metadata about the user that is needed/useful for achieving the goals of the system

I view the first two categories as generic system requirements. They can be abstracted into a core open source system and will be useful wherever that system is applied.

The third category will be specific to the application and shouldn't be integrated into the core open source base to avoid limiting the core system's applicability. 

So the question is, how can the descriptive metadata be defined in a way that is reasonably generic?

My idea is to take advantage of the part of the system design that assumes the creation of a targeted, curated corpus of industry context. I conceived that for two reasons: a) it would make it easier to use less expensive open source LLMs and b) it would control the quality of the corpus that is being used to help organize the user data. 

Assuming that industry context is built, why not write one or more prompts to ask it which descriptors and metrics are most valuable. That should generate a list (perhaps in JSON). 

Use the list to mine each user document collection for the values associated with each of these metadata search terms. Then put those into a  DB (possibly NoSQL). We can then decide how to use that in the system searches that will follow. A rough sketch of that is shown below.

***
![Self-Discovering Metadata from Industry and Users](https://github.com/uzumeri/Cosolvent/blob/main/wikiAssets/wikiGraphics/MetadataExtractionSystem.png)