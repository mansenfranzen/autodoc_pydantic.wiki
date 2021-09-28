stateDiagram-v2
    direction LR

    state "Source\n&nbspCode" as po

    po --> AutoDocumenter: &nbspSphinx\nAutoDoc

    state AutoDocumenter {
        inspect --> generate 
    }

    AutoDocumenter --> AutoDirective: restructured\n&nbsp&nbsp&nbsp&nbsp&nbsp&nbspText

    state AutoDirective {
        wrap --> parse
    }
    
    AutoDirective --> Builder: DocUtil\n&nbspNodes

    state Builder {
        fetch --> build
    }

    Builder --> HTML
    Builder --> LaTex
    Builder --> ...


classDiagram
    direction LR
    class ClassDocumenter {
        generate()
    }

    class PydanticModelDocumenter {
        +objtype
        +option_spec
        +pydantic
        +can_document_member()
        +add_content()
    }


    PydanticModelDocumenter --|> ClassDocumenter: inherits 

    class PydanticDocumenterNamespace {
        +inspect
        +options
    }

    PydanticDocumenterNamespace --* PydanticModelDocumenter: *pydantic*\nattribute

    class ModelInspector {
        +fields
        +validators
        +config
    }

    class PydanticAutoDoc {
        +add_default_options()
        +is_true()
        +is_false()
    }

    ModelInspector --* PydanticDocumenterNamespace: *inspect*\nattribute
    PydanticAutoDoc --* PydanticDocumenterNamespace: *options*\nattribute
    

