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

