# Publication Example 
https://vivo-scholars-scholars.cloud.duke.edu/entities/publication/n4556

```graphql
query {
  document(id: "n4556") {
    type
    title
    abstractText
    authors {
      id
      label
    }
    publicationDate
    volume
    issue
    pageStart
    pageEnd
    doi
    translations{
      id
      label
    }
    publicationVenue{
     id
     label
   }
  }
}