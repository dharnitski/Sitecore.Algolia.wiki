## Reference

### Sample Configuration

      <field fieldName="reference" type="Score.ContentSearch.Algolia.ComputedFields.ReferenceField,Score.ContentSearch.Algolia">
           <target referenceFieldName="titleField"/>
       </field>

* referenceFieldName - field name that is used to render text. DisplayName is used if referenceFieldName is not provided.