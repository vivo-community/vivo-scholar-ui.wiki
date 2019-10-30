# Collection Example
```graphql
query {
  collectionsFacetedSearch(
    boosts:[],
    facets: [{field: "keywords"}],
    filters: [{field:"id", opKey:"EQUALS", value:"jou.0001-0340"}],
    paging: { pageSize:100, pageNumber: 0,
        sort:{ 
          orders: [{direction: ASC, property:"name"}]
        }  
    },
    query: "*",
  ) {
    content {
      abbreviation
      abstractText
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
      clazz
      doi
      editors{
        clazz
        id
        label
        rank
        syncIds
        type
      }
      eissn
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
      id
      image
      isAbout{
        clazz
        id
        label
        syncIds
        type
      }
      issn
      keywords
      mentions{
        clazz
        id
        label
        syncIds
        type
      }
      modTime
      name
      oclcnum
      outputOfProcessOrEvent{
        clazz
        id
        label
        syncIds
        type
      }
      participatesIn{
        clazz
        id
        label
        syncIds
        
      }
      publicationDate
      publicationVenueFor{
        clazz
        id
        label
        syncIds
        
      }
      publisher{
        clazz
        id
        label
        syncIds
        type
      }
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
      translators{
        clazz
        id
        label
        syncIds
        type
      }
      type
      websites{
        clazz
        id
        label
        syncIds
        url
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
# Concept Example
```graphql
query {
  conceptsFacetedSearch(
    boosts:[],
    facets: [{field: "keywords"}],
    filters: [{field:"name", opKey:"EQUALS", value:"Semantic Web"}],
    paging: { pageSize:100, pageNumber: 0,
        sort:{ 
          orders: [{direction: ASC, property:"name"}]
        }  
    },
    query: "*",
  ) {
    content {
      associatedDepartments{
          clazz
          id
          label
          syncIds
      }
      awardConferredBy{
        clazz
          id
          label
          syncIds
        	type
      }
      awardConferredByPreferredLabel
      awardOrHonorFor{
         clazz
          id
          label
          syncIds
        	type
      }
      broaderConcepts{
         clazz
          id
          label
          syncIds
        	type
      }
      clazz
      id
      image
      modTime
      name
      narrowerConcepts{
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
        	recipientName
          syncIds
        	
      }
      relatedConcepts{
         clazz
          id
          label
          syncIds
        	type
      }
      researchAreaOf{
         clazz
          id
          label
        organizations{
          clazz
          id
          label
          syncIds
                    
        }
          syncIds
        	title
      }
      sameAs{
        clazz
          id
          label
          syncIds
      }
      syncIds
      thumbnail
      type
      websites{
        clazz
          id
          label
          syncIds
        url
      }
      yearAwarded  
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