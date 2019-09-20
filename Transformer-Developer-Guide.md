# Transformer Developer Guide
Welcome to the Transformer developer guide. The document shows you how to define the translation hints with YANG extensions and write special translation codes using APIs in the Transformer framework. If you are brand new to Translib/Transformer, start with the [HLD](https://github.com/project-arlo/SONiC/blob/master/doc/mgmt/Management%20Framework.md#3227-transformer)


Transformer provides an underlying building block for developers to translate data from YANG to ABNF/Redis schema and vice versa, using YANG extensions along the YANG paths. At run time, the YANG extensions are mapped to an in-memory Transformer Spec that provides two-way mapping between YANG and ABNF/Redis schema for Transformer to perform data translation while processing SET/GET operations.

In case that SONiC YANG modules are used by NBI applications, the Transformer performs 1:1 mapping between a YANG object and a SONiC DB object without a need to write special translation codes. 

If you use the openconfig YANGs for NBI applications, you may need special handling to translate data between YANG and ABNF schema. In such case, you can annotate YANG extensions and write callbacks to perform translations where required.

In either case, the default application - common-app.go - generically handles both SET and GET requests with  data translated by Transformer. Please refer to the appendix - sequence diagram that shows interactions within Translib.
 
## 1. Generate the annotation template file
The goyang package is extended to generate the template annotation file for any input yang files. A new output format type "annotate" can be used to generate the template annotation file.

The goyang usage is as below:
`Usage: goyang [-?] [--format FORMAT] [--ignore-circdep] [--path DIR[,DIR...]] [--trace TRACEFILE] [FORMAT OPTIONS] [SOURCE] [...]
  -?, --help  display help
      --format=FORMAT
              format to display: annotate, tree, types
      --ignore-circdep
              ignore circular dependencies between submodules
      --path=DIR[,DIR...]
              comma separated list of directories to add to search path
      --trace=TRACEFILE
              write trace into to TRACEFILE

 Formats:
     annotate - generate template file for yang annotations

     tree - display in a tree format

     types - display found types
         --types_debug  display debug information
         --types_verbose
                        include base information
