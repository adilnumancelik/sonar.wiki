# **Query base** <br/>
`https://eutils.ncbi.nlm.nih.gov/entrez/eutils/`
# **Documentation** <br/>
[Link](https://www.ncbi.nlm.nih.gov/books/NBK25500/#chapter1.Downloading_Document_Summaries)
# **Useful queries** <br/>

## Search <br/>
### Format
`https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=<database>&term=<query>` <br/>
database can be pubmed, protein etc. <br/>
Can be used to search for any term or DOIs. 
### Example
`https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=10.1126/science.1165395`

This query returns this xml:

``` xml
<eSearchResult>
  <Count>1</Count>
  <RetMax>1</RetMax>
  <RetStart>0</RetStart>
  <IdList>
    <Id>19008416</Id>
  </IdList>
  <TranslationSet/>
  <TranslationStack>
    <TermSet>
      <Term>10.1126/science.1165395[All Fields]</Term>
      <Field>All Fields</Field>
      <Count>1</Count>
      <Explode>N</Explode>
    </TermSet>
    <OP>GROUP</OP>
  </TranslationStack>
  <QueryTranslation>10.1126/science.1165395[All Fields]</QueryTranslation>
</eSearchResult>

```

## Document Summaries: <br/>
### Format

`https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esummary.fcgi?db=<database>&id=<uid_list>`

Using the id returned from doi search we can get document summaries.
### Example
`https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esummary.fcgi?db=pubmed&id=6678417,9507199,28558982,28558984,28558988,28558990,19008416`





