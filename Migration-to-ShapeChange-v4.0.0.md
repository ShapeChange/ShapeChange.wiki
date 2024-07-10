This wiki page documents the mappings for package and class names, from ShapeChange version 3.1.0 to version 4.0.0. Class mappings are only provided for the classes that are stated in ShapeChange configuration files: model, model validator, transformer and target classes. The class mappings can be used to update a pre-4.0.0-ShapeChange-configuration.

# Class Mapping

<html>
<body>


3.1   model, model validator, transformer and target classes | 4.0 model, model validator,   transformer and target classes
-- | --
de.interactive_instruments.ShapeChange.Model.EA.EADocument | de.interactive_instruments.shapechange.ea.model.EADocument
de.interactive_instruments.ShapeChange.Model.Generic.GenericModel | de.interactive_instruments.shapechange.core.model.generic.GenericModel
de.interactive_instruments.ShapeChange.Model.Xmi10.Xmi10Document | de.interactive_instruments.shapechange.core.model.xmi10.Xmi10Document
de.interactive_instruments.ShapeChange.ModelValidation.Basic.BasicModelValidator | de.interactive_instruments.shapechange.core.modelvalidation.basic.BasicModelValidator
de.interactive_instruments.ShapeChange.Target.AppConfiguration.AppConfiguration | de.interactive_instruments.shapechange.core.target.appconfiguration.AppConfiguration
de.interactive_instruments.ShapeChange.Target.ArcGISWorkspace.ArcGISWorkspace | de.interactive_instruments.shapechange.ea.target.arcgisworkspace.ArcGISWorkspace
de.interactive_instruments.ShapeChange.Target.CDB.CDB | de.interactive_instruments.shapechange.core.target.cdb.CDB
de.interactive_instruments.ShapeChange.Target.Codelists.CodelistDictionaries | de.interactive_instruments.shapechange.core.target.codelists.CodelistDictionaries
de.interactive_instruments.ShapeChange.Target.Codelists.CodelistDictionariesML | de.interactive_instruments.shapechange.core.target.codelists.CodelistDictionariesML
de.interactive_instruments.ShapeChange.Target.Codelists.CodelistRegister | de.interactive_instruments.shapechange.core.target.codelists.CodelistRegister
de.interactive_instruments.ShapeChange.Target.Definitions.Definitions | de.interactive_instruments.shapechange.core.target.definitions.Definitions
de.interactive_instruments.ShapeChange.Target.Diff.DiffTarget | de.interactive_instruments.shapechange.core.target.diff.DiffTarget
de.interactive_instruments.ShapeChange.Target.EA.UmlModel | de.interactive_instruments.shapechange.ea.target.uml.UmlModel
de.interactive_instruments.ShapeChange.Target.FOL2Schematron.FOL2Schematron | de.interactive_instruments.shapechange.core.target.fol2schematron.FOL2Schematron
de.interactive_instruments.ShapeChange.Target.FeatureCatalogue.FeatureCatalogue | de.interactive_instruments.shapechange.core.target.featurecatalogue.FeatureCatalogue
de.interactive_instruments.ShapeChange.Target.GeoPackage.GeoPackageTemplate | de.interactive_instruments.shapechange.core.target.geopackage.GeoPackageTemplate
de.interactive_instruments.ShapeChange.Target.JSON.JsonSchemaTarget | de.interactive_instruments.shapechange.core.target.json.JsonSchemaTarget
de.interactive_instruments.ShapeChange.Target.KML.XSLT | de.interactive_instruments.shapechange.core.target.kml.XSLT
de.interactive_instruments.ShapeChange.Target.Ldproxy.Config | de.interactive_instruments.shapechange.core.target.ldproxy.Config
de.interactive_instruments.ShapeChange.Target.Ldproxy2.Ldproxy2Target | de.interactive_instruments.shapechange.core.target.ldproxy2.Ldproxy2Target
de.interactive_instruments.ShapeChange.Target.Mapping.Excel | de.interactive_instruments.shapechange.core.target.mapping.Excel
de.interactive_instruments.ShapeChange.Target.Metadata.ApplicationSchemaMetadata | de.interactive_instruments.shapechange.core.target.metadata.ApplicationSchemaMetadata
de.interactive_instruments.ShapeChange.Target.ModelExport.ModelExport | de.interactive_instruments.shapechange.core.target.modelexport.ModelExport
de.interactive_instruments.ShapeChange.Target.Ontology.OWLISO19150 | de.interactive_instruments.shapechange.core.target.ontology.OWLISO19150
de.interactive_instruments.ShapeChange.Target.Ontology.RDF | de.interactive_instruments.shapechange.core.target.ontology.RDF
de.interactive_instruments.ShapeChange.Target.OpenApi.OpenApiDefinition | de.interactive_instruments.shapechange.core.target.openapi.OpenApiDefinition
de.interactive_instruments.ShapeChange.Target.ProfileTransfer.ProfileTransferEA | de.interactive_instruments.shapechange.ea.target.profiletransfer.ProfileTransferEA
de.interactive_instruments.ShapeChange.Target.ReplicationSchema.ReplicationXmlSchema | de.interactive_instruments.shapechange.core.target.replicationschema.ReplicationXmlSchema
de.interactive_instruments.ShapeChange.Target.SQL.SqlDdl | de.interactive_instruments.shapechange.core.target.sql.SqlDdl
de.interactive_instruments.ShapeChange.Target.Statistics.ApplicationSchemaStatistic | de.interactive_instruments.shapechange.core.target.statistics.ApplicationSchemaStatistic
de.interactive_instruments.ShapeChange.Target.XmlSchema.XmlSchema | de.interactive_instruments.shapechange.core.target.xmlschema.XmlSchema
de.interactive_instruments.ShapeChange.Target.gfs.GfsTemplateTarget | de.interactive_instruments.shapechange.core.target.gfs.GfsTemplateTarget
de.interactive_instruments.ShapeChange.Transformation.AIXM.AIXMSchemaMerger | de.interactive_instruments.shapechange.core.transformation.aixm.AIXMSchemaMerger
de.interactive_instruments.ShapeChange.Transformation.Adding.AttributeCreator | de.interactive_instruments.shapechange.core.transformation.adding.AttributeCreator
de.interactive_instruments.ShapeChange.Transformation.Adding.CodeListLoader | de.interactive_instruments.shapechange.core.transformation.adding.CodeListLoader
de.interactive_instruments.ShapeChange.Transformation.CityGML.CityGMLTransformer | de.interactive_instruments.shapechange.core.transformation.citygml.CityGMLTransformer
de.interactive_instruments.ShapeChange.Transformation.Constraints.ConstraintConverter | de.interactive_instruments.shapechange.core.transformation.constraints.ConstraintConverter
de.interactive_instruments.ShapeChange.Transformation.Constraints.ConstraintLoader | de.interactive_instruments.shapechange.core.transformation.constraints.ConstraintLoader
de.interactive_instruments.ShapeChange.Transformation.Constraints.ConstraintParserAndValidator | de.interactive_instruments.shapechange.core.transformation.constraints.ConstraintParserAndValidator
de.interactive_instruments.ShapeChange.Transformation.Descriptors.DescriptorTransformer | de.interactive_instruments.shapechange.core.transformation.descriptors.DescriptorTransformer
de.interactive_instruments.ShapeChange.Transformation.Flattening.AssociationClassMapper | de.interactive_instruments.shapechange.core.transformation.flattening.AssociationClassMapper
de.interactive_instruments.ShapeChange.Transformation.Flattening.Flattener | de.interactive_instruments.shapechange.core.transformation.flattening.Flattener
de.interactive_instruments.ShapeChange.Transformation.Identity.IdentityTransform | de.interactive_instruments.shapechange.core.transformation.identity.IdentityTransform
de.interactive_instruments.ShapeChange.Transformation.LinkedDocument.LinkedDocumentTransformer | de.interactive_instruments.shapechange.core.transformation.linkeddocument.LinkedDocumentTransformer
de.interactive_instruments.ShapeChange.Transformation.ModelCleaner.ModelCleaner | de.interactive_instruments.shapechange.core.transformation.modelcleaner.ModelCleaner
de.interactive_instruments.ShapeChange.Transformation.Naming.NamingModifier | de.interactive_instruments.shapechange.core.transformation.naming.NamingModifier
de.interactive_instruments.ShapeChange.Transformation.Profiling.ProfileConstraintTransformer | de.interactive_instruments.shapechange.core.transformation.profiling.ProfileConstraintTransformer
de.interactive_instruments.ShapeChange.Transformation.Profiling.ProfileLoader | de.interactive_instruments.shapechange.core.transformation.profiling.ProfileLoader
de.interactive_instruments.ShapeChange.Transformation.Profiling.Profiler | de.interactive_instruments.shapechange.core.transformation.profiling.Profiler
de.interactive_instruments.ShapeChange.Transformation.TaggedValues.TaggedValueTransformer | de.interactive_instruments.shapechange.core.transformation.taggedvalues.TaggedValueTransformer
de.interactive_instruments.ShapeChange.Transformation.TypeConversion.TypeConverter | de.interactive_instruments.shapechange.core.transformation.typeconversion.TypeConverter

</body>
</html>


# Package Mapping

<html>
<body>

3.1   package name | 4.0 package name
-- | --
de.interactive_instruments.ShapeChange | de.interactive_instruments.shapechange.core
de.interactive_instruments.ShapeChange.FOL | de.interactive_instruments.shapechange.core.fol
de.interactive_instruments.ShapeChange.Fop | de.interactive_instruments.shapechange.core.fop
de.interactive_instruments.ShapeChange.Model | de.interactive_instruments.shapechange.core.model
de.interactive_instruments.ShapeChange.Model.EA | de.interactive_instruments.shapechange.ea.model
de.interactive_instruments.ShapeChange.Model.Generic | de.interactive_instruments.shapechange.core.model.generic
de.interactive_instruments.ShapeChange.Model.Generic.reader | de.interactive_instruments.shapechange.core.model.generic.reader
de.interactive_instruments.ShapeChange.Model.Writer | de.interactive_instruments.shapechange.core.model.writer
de.interactive_instruments.ShapeChange.Model.Xmi10 | de.interactive_instruments.shapechange.core.model.xmi10
de.interactive_instruments.ShapeChange.ModelDiff | de.interactive_instruments.shapechange.core.modeldiff
de.interactive_instruments.ShapeChange.ModelValidation | de.interactive_instruments.shapechange.core.modelvalidation
de.interactive_instruments.ShapeChange.ModelValidation.Basic | de.interactive_instruments.shapechange.core.modelvalidation.basic
de.interactive_instruments.ShapeChange.Ocl | de.interactive_instruments.shapechange.core.ocl
de.interactive_instruments.ShapeChange.Profile | de.interactive_instruments.shapechange.core.profile
de.interactive_instruments.ShapeChange.SBVR | de.interactive_instruments.shapechange.core.sbvr
de.interactive_instruments.ShapeChange.Target | de.interactive_instruments.shapechange.core.target
de.interactive_instruments.ShapeChange.Target.AppConfiguration | de.interactive_instruments.shapechange.core.target.appconfiguration
de.interactive_instruments.ShapeChange.Target.ArcGISWorkspace | de.interactive_instruments.shapechange.ea.target.arcgisworkspace
de.interactive_instruments.ShapeChange.Target.CDB | de.interactive_instruments.shapechange.core.target.cdb
de.interactive_instruments.ShapeChange.Target.Codelists | de.interactive_instruments.shapechange.core.target.codelists
de.interactive_instruments.ShapeChange.Target.Definitions | de.interactive_instruments.shapechange.core.target.definitions
de.interactive_instruments.ShapeChange.Target.Diff | de.interactive_instruments.shapechange.core.target.diff
de.interactive_instruments.ShapeChange.Target.EA | de.interactive_instruments.shapechange.ea.target.uml
de.interactive_instruments.ShapeChange.Target.FOL2Schematron | de.interactive_instruments.shapechange.core.target.fol2schematron
de.interactive_instruments.ShapeChange.Target.FeatureCatalogue | de.interactive_instruments.shapechange.core.target.featurecatalogue
de.interactive_instruments.ShapeChange.Target.GeoPackage | de.interactive_instruments.shapechange.core.target.geopackage
de.interactive_instruments.ShapeChange.Target.gfs | de.interactive_instruments.shapechange.core.target.gfs
de.interactive_instruments.ShapeChange.Target.JSON | de.interactive_instruments.shapechange.core.target.json
de.interactive_instruments.ShapeChange.Target.JSON.config | de.interactive_instruments.shapechange.core.target.json.config
de.interactive_instruments.ShapeChange.Target.JSON.json | de.interactive_instruments.shapechange.core.target.json.json
de.interactive_instruments.ShapeChange.Target.JSON.jsonschema | de.interactive_instruments.shapechange.core.target.json.jsonschema
de.interactive_instruments.ShapeChange.Target.KML | de.interactive_instruments.shapechange.core.target.kml
de.interactive_instruments.ShapeChange.Target.Ldproxy | de.interactive_instruments.shapechange.core.target.ldproxy
de.interactive_instruments.ShapeChange.Target.Ldproxy2 | de.interactive_instruments.shapechange.core.target.ldproxy2
de.interactive_instruments.ShapeChange.Target.Ldproxy2.provider | de.interactive_instruments.shapechange.core.target.ldproxy2.provider
de.interactive_instruments.ShapeChange.Target.Ldproxy2.provider.coretable | de.interactive_instruments.shapechange.core.target.ldproxy2.provider.coretable
de.interactive_instruments.ShapeChange.Target.Ldproxy2.provider.sql | de.interactive_instruments.shapechange.core.target.ldproxy2.provider.sql
de.interactive_instruments.ShapeChange.Target.Ldproxy2.service | de.interactive_instruments.shapechange.core.target.ldproxy2.service
de.interactive_instruments.ShapeChange.Target.Mapping | de.interactive_instruments.shapechange.core.target.mapping
de.interactive_instruments.ShapeChange.Target.Metadata | de.interactive_instruments.shapechange.core.target.metadata
de.interactive_instruments.ShapeChange.Target.ModelExport | de.interactive_instruments.shapechange.core.target.modelexport
de.interactive_instruments.ShapeChange.Target.Ontology | de.interactive_instruments.shapechange.core.target.ontology
de.interactive_instruments.ShapeChange.Target.OpenApi | de.interactive_instruments.shapechange.core.target.openapi
de.interactive_instruments.ShapeChange.Target.ProfileTransfer | de.interactive_instruments.shapechange.ea.target.profiletransfer
de.interactive_instruments.ShapeChange.Target.ReplicationSchema | de.interactive_instruments.shapechange.core.target.replicationschema
de.interactive_instruments.ShapeChange.Target.SQL | de.interactive_instruments.shapechange.core.target.sql
  | de.interactive_instruments.shapechange.ea.target.sql.databasemodel
de.interactive_instruments.ShapeChange.Target.SQL.expressions | de.interactive_instruments.shapechange.core.target.sql.expressions
de.interactive_instruments.ShapeChange.Target.SQL.naming | de.interactive_instruments.shapechange.core.target.sql.naming
de.interactive_instruments.ShapeChange.Target.SQL.structure | de.interactive_instruments.shapechange.core.target.sql.structure
de.interactive_instruments.ShapeChange.Target.Statistics | de.interactive_instruments.shapechange.core.target.statistics
de.interactive_instruments.ShapeChange.Target.XmlSchema | de.interactive_instruments.shapechange.core.target.xmlschema
de.interactive_instruments.ShapeChange.Target.sql_encoding_util | de.interactive_instruments.shapechange.core.target.sql_encoding_util
de.interactive_instruments.ShapeChange.Target.xml_encoding_util | de.interactive_instruments.shapechange.core.target.xml_encoding_util
de.interactive_instruments.ShapeChange.TargetHelper | de.interactive_instruments.shapechange.core.targethelper
de.interactive_instruments.ShapeChange.Transformation | de.interactive_instruments.shapechange.core.transformation
de.interactive_instruments.ShapeChange.Transformation.AIXM | de.interactive_instruments.shapechange.core.transformation.aixm
de.interactive_instruments.ShapeChange.Transformation.Adding | de.interactive_instruments.shapechange.core.transformation.adding
de.interactive_instruments.ShapeChange.Transformation.CityGML | de.interactive_instruments.shapechange.core.transformation.citygml
de.interactive_instruments.ShapeChange.Transformation.Constraints | de.interactive_instruments.shapechange.core.transformation.constraints
de.interactive_instruments.ShapeChange.Transformation.Descriptors | de.interactive_instruments.shapechange.core.transformation.descriptors
de.interactive_instruments.ShapeChange.Transformation.Flattening | de.interactive_instruments.shapechange.core.transformation.flattening
de.interactive_instruments.ShapeChange.Transformation.Identity | de.interactive_instruments.shapechange.core.transformation.identity
de.interactive_instruments.ShapeChange.Transformation.LinkedDocument | de.interactive_instruments.shapechange.core.transformation.linkeddocument
de.interactive_instruments.ShapeChange.Transformation.ModelCleaner | de.interactive_instruments.shapechange.core.transformation.modelcleaner
de.interactive_instruments.ShapeChange.Transformation.Naming | de.interactive_instruments.shapechange.core.transformation.naming
de.interactive_instruments.ShapeChange.Transformation.Profiling | de.interactive_instruments.shapechange.core.transformation.profiling
de.interactive_instruments.ShapeChange.Transformation.TaggedValues | de.interactive_instruments.shapechange.core.transformation.taggedvalues
de.interactive_instruments.ShapeChange.Transformation.TypeConversion | de.interactive_instruments.shapechange.core.transformation.typeconversion
de.interactive_instruments.ShapeChange.UI | de.interactive_instruments.shapechange.core.ui
de.interactive_instruments.ShapeChange.Util | de.interactive_instruments.shapechange.core.util
de.interactive_instruments.ShapeChange.Util.docx | de.interactive_instruments.shapechange.core.util.docx
de.interactive_instruments.ShapeChange.Util.ea | de.interactive_instruments.shapechange.ea.util

</body>
</html>
