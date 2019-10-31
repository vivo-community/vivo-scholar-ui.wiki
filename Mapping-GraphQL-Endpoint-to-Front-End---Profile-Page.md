### Run queries here: https://scholars-discovery-scholars.cloud.duke.edu/gui
Goal: To facilitate discussions around mapping the GraphQL endpoint to the front-end. The following queries assign all possible data elements in personsFacetedSearch to sections that roughly match the mockups.  Let's confirm which data elements should stay and need to be accounted for in the mockups (profile page, entity pages, and search).

Some questions are:
1. Which of data sections will be in VIVO Scholars and which tab will it fall under?
2. For each data section, which attributes will get used in the front-end?  Can we suppress the others from GraphQL?
3. For each data section, which attributes are needed but missing?  
4. How is "type" used versus "clazz"? "Label" vs "Name"?  Do we need both and if so, could we make the distinction clearer?
5.  For our sample data set, could we setup a 3-5 people with all of (or most of) these attributes?

# About Section (including Photo, Education/Training, Positions)
```graphql
query {
  personsFacetedSearch(
    facets: [{field: "keywords"}],
    filters: [{field:"id", opKey:"EQUALS", value:"orcid0000-0003-1088-1043"}],
    paging: { pageSize:100, pageNumber: 0,
        sort:{ 
          orders: [{direction: ASC, property:"name"}]
        }  
    },
    query: "*",
  ) {
    content {
      #could we combine these three and construct a new attribute of "name FML" and then remove the individual attributes?
    firstName #yes
		middleName #yes
		lastName #yes
		name #don't want last, first...not sure if we'd need it anywhere else, but not on the about page
      #If we support all of these IDs, where would we display them?
    id #yes, this would be the public id
		uid #yes, 
		uin #what is this?
		scopusId #no
		healthCareProviderId #no
		eraCommonsId #no
		netid #no
		orcidId #on the publications page
    researcherId #no
		isiResearcherId #no
		isni #no
      overview # on the about page
      researchOverview # on either the about page
      researchAreas{ #research tab below publications
        clazz
        id
        label
        syncIds
        
      }
    #Can we combine these to Image with two subselections of "originalImage" and "thumbnailImage"?  
    image #rename imageOriginal
		thumbnail #rename imageThumbnail
      
   }   
    
    page {
      totalPages
      number
      size
      totalElements
    }
    facets {
      field
      entries {
        content { 
          value
          count 
        }
      }
    }
  }
}
```
# Contact Info
```graphql
query {
  personsFacetedSearch(
    facets: [{field: "keywords"}],
    filters: [{field:"id", opKey:"EQUALS", value:"orcid0000-0002-1304-8447"}],
    paging: { pageSize:100, pageNumber: 0,
        sort:{ 
          orders: [{direction: ASC, property:"name"}]
        }  
    },
    query: "*",
  ) {
    content {
      
    	additionalEmails #OVERVIEW SECTION. Rename to "emails".
      email #Remove
      primaryEmail #Remove
      phone #keep
      fax #no
      #Of these , don't know if we need all of the separate attributes, or if they can be combined
      streetAddress #yes
      locality #is this city? rename
      postalCode #yes
      country #yes
      geographicLocation #yes
      locatedInFacility #No
   
    
    
    }   
    
    page {
      totalPages
      number
      size
      totalElements
    }
    facets {
      field
      entries {
        content { 
          value
          count 
        }
      }
    }
  }
}


```
# Professional Links
```graphql
query {
  personsFacetedSearch(
    facets: [{field: "keywords"}],
    filters: [{field:"id", opKey:"EQUALS", value:"orcid0000-0002-1304-8447"}],
    paging: { pageSize:100, pageNumber: 0,
        sort:{ 
          orders: [{direction: ASC, property:"name"}]
        }  
    },
    query: "*",
  ) {
    content {
      
    websites{ #listed alphabetically
	clazz #remove
	id 
	label
	syncIds #remove
	url}
	youtube #remove
	twitter	#remove
      
    }   
    
    page {
      totalPages
      number
      size
      totalElements
    }
    facets {
      field
      entries {
        content { 
          value
          count 
        }
      }
    }
  }
}
```
# Background/Education
```graphql
query {
  personsFacetedSearch(
    facets: [{field: "keywords"}],
    filters: [{field:"id", opKey:"EQUALS", value:"orcid0000-0002-1304-8447"}],
    paging: { pageSize:100, pageNumber: 0,
        sort:{ 
          orders: [{direction: ASC, property:"name"}]
        }  
    },
    query: "*",
  ) {
    content {
      
 #degrees, training, and credentials would all be sorted together
      educationAndTraining{ 
				abbreviation #yes
				clazz #?
				endDate #yes
				field #yes
				id #yes
				info #no
				label #remove
				name #no
				organization {
          clazz #?
          id #?
          label #yes
          syncIds #no 
        }
				startDate #yes
				syncIds #remove
			  }
      credentials{ #yes, mix this in with education and training
				clazz
				dateIssued
				  id #?
				  label #example D.N.P. Board of Anesthesiology 1999
				  syncIds #?
			  }
      credentialEligibilityAttained{ #what is this? not for the beta

				clazz
				  id
				  label
				  syncIds
				type
			  }
    }   
    
    page {
      totalPages
      number
      size
      totalElements
    }
    facets {
      field
      entries {
        content { 
          value
          count 
        }
      }
    }
  }
}





```
# Positions
```graphql
query {
  personsFacetedSearch(
    facets: [{field: "keywords"}],
    filters: [{field:"id", opKey:"EQUALS", value:"orcid0000-0002-1304-8447"}],
    paging: { pageSize:100, pageNumber: 0,
        sort:{ 
          orders: [{direction: ASC, property:"name"}]
        }  
    },
    query: "*",
  ) {
    content {
      
    preferredTitle #yes, top of page
    #combine head of, then positions sorted alphabetically, then memberOf sorted alphabetically.
			 hrJobTitle #don't display. 
      headOf{ #keep for beta?
        clazz
        endDate #keep
        id
        label #keep
        organization{ #position orgs link to organization entity pages
          	clazz
          	id #
          	label #keep 
          	syncIds #remove
        }
        startDate
        syncIds
        type
      }
    memberOf{ #keep for beta?
        clazz
        endDate
        id
        label
        organization{
          	clazz
        		id
        		label
        		syncIds
        					}
        startDate
        syncIds
        type
      }
      positions{# might just want to keep id, title, type, dateTimeIntervalStart, dateTimeIntervalEnd, maybe abstractText if we want a description
        abstractText
        administeredBy{
          	clazz
          id
          label
          syncIds
          type
        }
        awardConferredBy {
          abbreviation
          clazz
          id
          label
          preferredLabel
          syncIds
          type
        }
        awardOrHonorFor{
           	clazz
          id
          label
          syncIds
          type
        }
        awardedBy{
          abbreviation
          clazz
          id
          label
          preferredLabel
          syncIds
          type
        }
        clazz
        coPrincipalInvestigators {
          clazz
          id
          label
          syncIds
        }
        contributors{
          	clazz
          id
          label
          syncIds
          type
        }
        dateTimeIntervalEnd
        dateTimeIntervalStart
        description
        directCosts
        geographicFocus {
          	clazz
          id
          label
          syncIds
          type
        }
        grantSubcontractedThrough{
          	clazz
          id
          label
          syncIds
          type
        }
        id
        image
        inheresIn{
          	clazz
          id
          label
          syncIds
          type
        }
        localAwardId
        modTime
        organization {
          	clazz
          id
          label
          syncIds
          
        }
        outputOf{#no
          	clazz
          id
          label
          syncIds
          type
                  }
        participatesIn {#no
          	clazz
          id
          label
          syncIds
          type
        }
        principalInvestigators{#no
          	clazz
          id
          label
          syncIds
          
        }
        providesFundingFor{#no
          	clazz
          id
          label
          syncIds
          type
        }
        receiptOf{#no
          	clazz
          id
          label
          syncIds
          type
        }
        sameAs{#no
          	clazz
          id
          label
          syncIds
          
        }
        specifiedOutputOf{#no
          	clazz
          id
          label
          syncIds
          type
        }
        sponsorAwardId#no
        subGrant {
          	clazz
          id
          label
          syncIds
          type
        }
        subGrantOf{#no
        	clazz
          id
          label
          syncIds
          type
        }
        subjectAreas{	clazz 
          id
          label
          syncIds
          type
        }
        supportedPublicationOrOtherWork{ #no
          	clazz
          id
          label
          syncIds
          type
        }
        syncIds
        title
        totalAwardAmount
        type #keep and use to separate org types on the org entity page
        websites{ # i don't think we need this one.  Different from professional links
          	clazz
          id
          label
          syncIds
          url
        }
        yearAwarded

      }
   
    
    }   
    
    page {
      totalPages
      number
      size
      totalElements
    }
    facets {
      field
      entries {
        content { 
          value
          count 
        }
      }
    }
  }
}




```
# Extra Stuff
```graphql
query {
  personsFacetedSearch(
    facets: [{field: "keywords"}],
    filters: [{field:"id", opKey:"EQUALS", value:"orcid0000-0002-1304-8447"}],
    paging: { pageSize:100, pageNumber: 0,
        sort:{ 
          orders: [{direction: ASC, property:"name"}]
        }  
    },
    query: "*",
  ) {
    content {
     clazz ##Overall, is there enough overlap between  "clazz" and "type" that we can keep only one?
     modTime #remove
     sameAs{ #remove all
          clazz 
          id
          label
          syncIds}
     type  #keep
     featuredProfileDisplay #Remove. TAMU's ontology extension. 
    }
    page {
      totalPages
      number
      size
      totalElements
    }
    facets {
      field
      entries {
        content { 
          value
          count 
        }
      }
    }
  }
}
```
# Teaching & Mentoring
```graphql
query {
  personsFacetedSearch(
    facets: [{field: "keywords"}],
    filters: [{field:"id", opKey:"EQUALS", value:"orcid0000-0002-1304-8447"}],
    paging: { pageSize:100, pageNumber: 0,
        sort:{ 
          orders: [{direction: ASC, property:"name"}]
        }  
    },
    query: "*",
  ) {
    content {
      
 
      advisee{   #Rename "advisorTo"
          candidacy #not sure what data goes in here..if there's a better name for this field
          clazz #how does this value compare to the type?  Maybe we just need one or the other.
          endDate
          id
          label
          startDate
          syncIds #Remove
          type}
      adviseeOf{ #TEACHING & MENTORING SECTION.  Rename "hasAdvisors"
          candidacy #not sure what data goes in here..if there's a better name for this field
          clazz #how does this value compare to the type?  Maybe we just need one or the other.
          endDate
          id
          label
          startDate
          syncIds
          type
      }
    }   
    
    page {
      totalPages
      number
      size
      totalElements
    }
    facets {
      field
      entries {
        content { 
          value
          count 
        }
      }
    }
  }
}

```
# Professional Activities
```graphql
query {
  personsFacetedSearch(
    facets: [{field: "keywords"}],
    filters: [{field:"id", opKey:"EQUALS", value:"orcid0000-0002-1304-8447"}],
    paging: { pageSize:100, pageNumber: 0,
        sort:{ 
          orders: [{direction: ASC, property:"name"}]
        }  
    },
    query: "*",
  ) {
    content {
      
 
   attendedEvents{ 
              clazz #how does this value compare to the type?  Maybe we just need one or the other.
              endDate
              id
              label
              startDate
              syncIds #Remove
              type
      }
      clinicalActivities{ 
           clazz #how does this value compare to the type?  Maybe we just need one or the other.
              endDate
              id
              label 
       				 role
              startDate
              syncIds #Remove
              type
      }
      
      professionalServiceActivities{
        	clazz
        	endDate
        id
        label
        role
        startDate
        syncIds
        type
      }
	   organizerOfEvent{
        clazz
        endDate
        id
        label
        startDate
        syncIds
        type
      }
      otherResearchActivities{
          clazz
        endDate
        id
        label
        role
        startDate
        syncIds

      }
      outreachAndCommunityServiceActivities{
        clazz
        endDate
        id
        label
        role
        startDate
        syncIds
        type
      }


    }   
    
    page {
      totalPages
      number
      size
      totalElements
    }
    facets {
      field
      entries {
        content { 
          value
          count 
        }
      }
    }
  }
}
```
# Awards & Honors
```graphql
query {
  personsFacetedSearch(
    facets: [{field: "keywords"}],
    filters: [{field:"id", opKey:"EQUALS", value:"orcid0000-0002-1304-8447"}],
    paging: { pageSize:100, pageNumber: 0,
        sort:{ 
          orders: [{direction: ASC, property:"name"}]
        }  
    },
    query: "*",
  ) {
    content {
      
 
        awardsAndHonors{ #NOT SURE WHICH SECTION THIS WOULD BE IN BUT WE NEED IT
        	clazz 
          date
          id
          label
          syncIds #Remove
      }
      clazz #how does this value compare to the type?  Maybe we just need one or the other.
    }   
  
    page {
      totalPages
      number
      size
      totalElements
    }
    facets {
      field
      entries {
        content { 
          value
          count 
        }
      }
    }
  }
}

```
# Grants/Funding
```graphql
query {
  personsFacetedSearch(
    facets: [{field: "keywords"}],
    filters: [{field:"id", opKey:"EQUALS", value:"orcid0000-0002-1304-8447"}],
    paging: { pageSize:100, pageNumber: 0,
        sort:{ 
          orders: [{direction: ASC, property:"name"}]
        }  
    },
    query: "*",
  ) {
    content {
      
 
        #GRANTS/FUNDING SECTION.  These three calls return grant. Could we...
      #1. Replace all three of these with a call that returns all grants regardless of role?
      #2. Model all the data like researcherOn and just include the "role" as a new sub-selection?
       coPrincipalInvestigatorOn 
       principalInvestigatorOn
       researcherOn{
          awardedBy {
            clazz
            id
            label
            preferredLabel
            syncIds }
                
        clazz
        endDate
        id
        label
        role
        startDate
        syncIds
      }
      
      id
    keywords
      name
      type
    }   
    
    page {
      totalPages
      number
      size
      totalElements
    }
    facets {
      field
      entries {
        content { 
          value
          count 
        }
      }
    }
  }
}
```
# Patents
```graphql
query {
  personsFacetedSearch(
    facets: [{field: "keywords"}],
    filters: [{field:"id", opKey:"EQUALS", value:"orcid0000-0002-1304-8447"}],
    paging: { pageSize:100, pageNumber: 0,
        sort:{ 
          orders: [{direction: ASC, property:"name"}]
        }  
    },
    query: "*",
  ) {
    content {
      
 
        assigneeForPatent{ 
          clazz
          date
          id
          label
          syncIds
          type
      }
    }   
    
    page {
      totalPages
      number
      size
      totalElements
    }
    facets {
      field
      entries {
        content { 
          value
          count 
        }
      }
    }
  }
}
```
# Publications
```graphql
query {
  personsFacetedSearch(
    facets: [{field: "keywords"}],
    filters: [{field:"id", opKey:"EQUALS", value:"orcid0000-0002-1304-8447"}],
    paging: { pageSize:100, pageNumber: 0,
        sort:{ 
          orders: [{direction: ASC, property:"name"}]
        }  
    },
    query: "*",
  ) {
    content {
      
 
    publications{
        abbreviation
        abstractText
        assignees{
          clazz
          id
          label
          syncIds
          type
        }
        authorList
        authors{
          clazz
          id
          label
          organizations{
            clazz
            id
            label
            syncIds
          }
          rank
          syncIds
          type

        }
        bookTitle
        chapter
        citations{
          clazz
          id
          label
          syncIds
          type
        }
        citedBy{
          clazz
          id
          label
          syncIds
          type
        }
        citesAsDataSource{
          clazz
          id
          label
          syncIds
          type
        }
        clazz
        dateFiled
        dateIssued
        documentParts{
          clazz
          id
          label
          syncIds
          type
        }
        documentationForProjectOrResource{
          clazz
          id
          label
          syncIds
          type
        }
        doi
        eanucc13
        edition
        editorList
        editors{
          clazz
          id
          label
          rank
          syncIds
          type
        }
        eissn
        etdChairedBy{
          clazz
          email
          id
          label
          organization {
            clazz
            id
            label
            syncIds}
          syncIds

        }
        features{
          clazz
          id
          label
          syncIds
          type
        }
        geographicFocus{
          clazz
          id
          label
          syncIds
          type
        }
        globalCitationFrequency{
          clazz
          id
          label
          syncIds
        }
        hasPublicationVenueFor{
          clazz
          id
          label
          syncIds
          
        }
        iclCode
        id
        identifier
        image
        isAbout{
          clazz
          id
          label
          syncIds
          type
        }
        isTemplate
        isbn10
        isbn13
        issn
        issue
        keywords
        lccn
        mentions{
          clazz
          id
          label
          syncIds
          type
        }
        modTime
        nihmsid
        numberOfPages
        oclcnum
        outputOfProcessOrEvent{
          clazz
          id
          label
          syncIds
          type
        }
        pageEnd
        pageStart
        participatesIn{
          clazz
          id
          label
          syncIds

        }
        patentNumber
        placeOfPublication
        pmcid
        pmid
        presentedAt{
          clazz
          id
          label
          syncIds
          type
        }
        publicationDate
        publicationVenue{
          clazz
          id
          label
          syncIds
          type
        }
        publisher{
          clazz
          id
          label
          syncIds
          type
        }
        receipts{
          clazz
          id
          label
          syncIds

        }
        reproducedIn{
          clazz
          id
          label
          syncIds
          type}
        reproduces{
          clazz
          id
          label
          syncIds
          type
        }
        restrictions
        sameAs{
          clazz
          id
          label
          syncIds

        }
        specifiedOutputOf{
          clazz
          id
          label
          syncIds
          type
        }
        status
        subjectAreas{
          clazz
          id
          label
          syncIds
          
        }
        supportedBy{
          clazz
          id
          label
          syncIds

        }
        syncIds
        thumbnail
        title
        translationOf{
          clazz
          id
          label
          syncIds
          type
        }
        translations{
          clazz
          id
          label
          syncIds
          type
        }
        translators{
          clazz
          id
          label
          syncIds
          type
        }
        type
        uri
        volume
        websites{
          clazz
          id
          label
          syncIds
          url
        }
      }
    }   
    
    page {
      totalPages
      number
      size
      totalElements
    }
    facets {
      field
      entries {
        content { 
          value
          count 
        }
      }
    }
  }
}

```
#  Publishing Activities- In Progress
```graphql
query {
  personsFacetedSearch(
    facets: [{field: "keywords"}],
    filters: [{field:"id", opKey:"EQUALS", value:"orcid0000-0002-1304-8447"}],
    paging: { pageSize:100, pageNumber: 0,
        sort:{ 
          orders: [{direction: ASC, property:"name"}]
        }  
    },
    query: "*",
  ) {
    content {
      
 
   researchOverview
           
      reviewerOf{

        clazz
        endDate
        id
        label
        startDate
        syncIds
        type
      }
	  
	   etdChairOf{
        clazz
        id
        label
        publicationDate
        syncIds
        url

      }
       
     
      translatorOf{
        clazz
        date
        id
        label
        syncIds
        type
      }
    }   
    
    page {
      totalPages
      number
      size
      totalElements
    }
    facets {
      field
      entries {
        content { 
          value
          count 
        }
      }
    }
  }
}
