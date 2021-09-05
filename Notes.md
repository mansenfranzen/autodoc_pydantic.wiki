===========
Explanation
===========

Design of `autodoc_pydantic`
============================

This section aims at developers and contributors who want to understand the design of `autodoc_pydantic` and how it integrates with sphinx and pydantic.
It intends to support understanding `autodoc_pydantic`'s code base.

Objective
---------

The main purpose of `autodoc_pydantic` is to improve auto-documentation for pydantic models. The default sphinx autodoc is not very well suited for pydantic models because it has no knowledge about pydantic specific concepts like validators, fields and constraints. `autodoc_pydantic` leverages the additional knowledge about pydantic to provide a more sophisticated documentation (please refer to examples).

Autodocumenters
----------------

In order to address `autodoc_pydantic`'s objective, custom auto-documenters are necessary to translate the additional knowledge about pydantic models into concrete documentation. For example, constraints could be added to pydantic fields or the model `Config` class information could be summarized in the model documentation.

From a technical point of view, the sphinx documentation provides a good `tutorial <https://www.sphinx-doc.org/en/master/development/tutorials/autodoc_ext.html>`_ as a starting point on how to write a custom auto-documenter. This was also the initial step going forward with the development of `autodoc_pydantic`. 

`autodoc_pydantic` provides the following customized auto-documenters located in `sphinxcontrib.autodoc_pydantic.autodoc`:

- PydanticModelDocumenter
- PydanticSettingsDocumenter
- PydanticFieldDocumenter
- PydanticValidatorDocumenter
- PydanticConfigClassDocumenter

Directives
----------

Using customized auto-documenters already allows for a great amount of modification regarding the content that can be represented by the default sphinx directives. For example, `autodoc_pydantic` could simply use the existing `py:method` directive to document pydantic validators. However, the default signature of pydantic validators does not convey valueable information because it most often just shows a single argument without letting us know which pydantic field is validated. Instead, we might want to put refrences to the validated fields directly into the header since this more relevant. This is not possible while relying on the default directives. Therefore, `autodoc_pydantic` additionally provides the following directives in `sphinxcontrib.autodoc_pydantic.directives` to further customize the documentation:

- pydantic_model
- pydantic_settings
- pydantic_field
- pydantic_validator
- pydantic_config

Inspection
----------

While `sphinx.ext.autodoc` already provides great tooling to inspect python objects (e.g. members, source name, imports), again it has no specific knowledge about pydantic models. The auto-documenters need to extract relevant information like pydantic fields and validators from pydantic models. This is accomplished by `sphinxcontrib.autodoc_pydantic.insepection`.



Adding new features
===================

One of **autodoc_pydantic** main strengths is its configurability. Each feature can be globally (affecting all pydantic objects via ``conf.py``) and locally (affecting only single directive via directive options) enabled or disabled. Hence, new features that change the default appearence or content of standard sphinx autodoc should be configurable, too.

This section describes how to add an explicit sort order for summary lists of pydantic models and settings. It serves as an example on how to add new feature.

More concretely, **autodoc_pydantic** may add summary lists for pydantic validators and fields via ``model_show_validator_summary`` and ``model_show_field_summary``, respectively. Those summary lists require a specific sort order. Intuitively, there are two main choices. First, sort fields or validators alphabetically. Second, keep the order given by source.

The following steps are required:

1. Add global configuration option to ``__init__.py``

First, we need to register a new global configuration option which will be configurable from the ``conf.py``. For our case, we are going to add the following to the function ``add_configuration_values``:

.. code-block:: python

   add(f'{stem}settings_summary_list_order', summary_list_order, True, str)
   add(f'{stem}model_summary_list_order', summary_list_order, True, str)

2. Add local configuruation option to ``autodoc.py``

Second, we want to allow our pydantic auto-documenters to accept directive options to overwrite globally set options. In this example, we need to modify ``OPTION_SPEC_MODEL`` and ``OPTION_SPEC_SETTINGS`` since pydantic models and settings are the configuration target. The ``OPTION_SPEC`` dictionaries contain all available directive options and their corresponding option validator functions:

.. code-block:: python

   OPTION_SPEC_SETTINGS = {

      # ...

      "settings-summary-list-order": option_one_of_factory(
         OptionsSummaryListOrder.values()
      ),

      # ...

   }


   OPTION_SPEC_MODEL = {

      # ...

      "model-summary-list-order": option_one_of_factory(
         OptionsSummaryListOrder.values()
      ),

      # ...

   }

3. Add test-cases



Specialized topics
==================

This section describes some specifics about the inner workings of sphinx and pydantic which became of importance while implementing certain features or fixing bugs. It captures knowledge which otherwise might get lost if not written down.

Understanding auto-documenters
------------------------------

Autodocumenters typically inspect a python object and generate corresponding reStructuredText (reST). The reST contains calls to sphinx directives, roles and so on and is in turn converted docutils nodes. The docutil nodes are then consumed by different builders to create the corresponding output (e.g. PDF, HTML).

An autodocumenter is not a sphinx directive in the first place because it does not generate docutil nodes. Instead as mentioned above, it creates reST (see `Documenter` base class for autodocumenters and its `generate` method). But how is the reST finally converted into docutil nodes?

When registering a autodocumenter via `app.add_autodocumenter(PydanticFieldDocumenter)`, it is wrapped with the generic `AutodocDirective`. This directive executes the autodocumenter, retrieves its reST and then converts the reST into docutils. 

The interesting part is how a given reST is converted into docutils nodes because this turns out to be very useful for different use cases when writing custom directives.
Writing your own directives outputting docutil nodes is rather low level and harder to learn in comparison to directives which can create arbitrary high level reST that then will be converted to docutil nodes generically. 
For example, part of `autodoc_pydantic`'s documentation is using this functionality to handle repetitive and error prone tasks (see `TabDocDirective`). More specifically, the actual conversion from reST to docutil nodes is done in `parse_generated_content`.