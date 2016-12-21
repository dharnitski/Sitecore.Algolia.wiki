## AlgoliaIndexConfiguration

`AlgoliaIndexConfiguration` inherited from `ProviderIndexConfiguration`. It includes only ane additional property `TagsProcessor`

Custom Configuration:
* `MaxFieldLength` - defines max content length in field that will be pushed to the index. This is a solution for default content size Algolia limitation. https://www.algolia.com/doc/faq/basics/is-there-a-size-limit-for-my-index-records. Default value is 4000 bytes.   
* `IncludeTemplateId` - with this boolean option Template Id is added to Index Document. 

### Sample

    <contentSearch>
      <indexConfigurations>
        <testAlgoliaIndexConfiguration type="Score.ContentSearch.Algolia.AlgoliaIndexConfiguration, Score.ContentSearch.Algolia">
          <MaxFieldLength>4000</MaxFieldLength>
          <IncludeTemplateId>true</IncludeTemplateId>
          <DocumentOptions type="Sitecore.ContentSearch.DocumentBuilderOptions, Sitecore.ContentSearch">
            <indexAllFields>true</indexAllFields>
            <!--<include hint="list:AddIncludedTemplate">
              <HomePage>{9CAAECFD-3BEB-44B1-9BE5-F7E30811EF2D}</HomePage>
              <ContentPage>{520A275F-6104-4690-8BCD-36B86BAD8D4E}</ContentPage>
            </include>-->
            <exclude hint="list:AddExcludedField">
          <TagsProcessor type="Score.ContentSearch.Algolia.AlgoliaTagsProcessor, Score.ContentSearch.Algolia">
          </TagsProcessor>
          <fields hint="raw:AddComputedIndexField">
          </fields>
          <fieldReaders type="Sitecore.ContentSearch.FieldReaders.FieldReaderMap, Sitecore.ContentSearch">
            <mapFieldByTypeName hint="raw:AddFieldReaderByFieldTypeName">
              <fieldReader fieldTypeName="date|datetime"                                      fieldNameFormat="{0}" fieldReaderType="Score.ContentSearch.Algolia.FieldReaders.DateFieldReader, Score.ContentSearch.Algolia" />
              <fieldReader fieldTypeName="droplink|droptree|grouped droplink|tree"            fieldNameFormat="{0}" fieldReaderType="Score.ContentSearch.Algolia.FieldReaders.ReferenceFieldReader, Score.ContentSearch.Algolia" />
              <fieldReader fieldTypeName="number"                                             fieldNameFormat="{0}" fieldReaderType="Score.ContentSearch.Algolia.FieldReaders.NumberFieldReader, Score.ContentSearch.Algolia" />
              <fieldReader fieldTypeName="geolocation"                                        fieldNameFormat="{0}" fieldReaderType="Score.ContentSearch.Algolia.FieldReaders.GeoLocationFieldReader, Score.ContentSearch.Algolia" />
            </mapFieldByTypeName>
          </fieldReaders>
          <documentBuilderType>Score.ContentSearch.Algolia.AlgoliaDocumentBuilder, Score.ContentSearch.Algolia</documentBuilderType>
        </testAlgoliaIndexConfiguration>
      </indexConfigurations>
    </contentSearch>

### DocumentOptions exclusions

Recommended index strategy with Algolia is `Domain Index`. You can find more details in my blog [post](http://jockstothecore.com/indexing-patterns-in-sitecore/). Only business related fields are stored in the index with that pattern. Some extra fields to be added to exclusion list:
    
    <DocumentOptions>
        <exclude>
           <!--all the exclusion fields from Sitecore.ContentSearch.Lucene.DefaultIndexConfiguration.config should be here-->
           <!--Sitecore8-->
           <__hidden>{39C4902E-9960-4469-AEEF-E878E9C8218F}</__hidden>
           <__bucketable>{C9283D9E-7C29-4419-9C28-5A5C8FF53E84}</__bucketable>
           <__is_bucket>{D312103C-B36C-4CA5-864A-C85F9ABDA503}</__is_bucket>
           <!--Sitecore8.1-->
           <__Final_Renderings>{04BF00DB-F5FB-41F7-8AB7-22408372A981}</__Final_Renderings>
           <__enforce_version_presence>{61CF7151-0CBD-4DB4-9738-D753A55A6E65}</__enforce_version_presence>
           <__enable_item_fallback>{FD4E2050-186C-4375-8B99-E8A85DD7436E}</__enable_item_fallback>
           <__content_test>{700F4AAD-AD3B-4058-8673-A0CEE765A1F7}</__content_test>
      </exclude>
    </DocumentOptions>
  

## AlgoliaTagsProcessor

### Sample

    <TagsProcessor type="Score.ContentSearch.Algolia.AlgoliaTagsProcessor, Score.ContentSearch.Algolia">
      <Tags hint="list:AddTagConfig">
        <Tag type="Score.ContentSearch.Algolia.AlgoliaTagConfig, Score.ContentSearch.Algolia">
          <FieldName>ancestors</FieldName>
          <HideField>true</HideField>
          <TagPreffix>c_</TagPreffix>
        </Tag>
        <Tag type="Score.ContentSearch.Algolia.AlgoliaTagConfig, Score.ContentSearch.Algolia">
           <FieldName>_language</FieldName>
        </Tag>
      </Tags>
    </TagsProcessor>