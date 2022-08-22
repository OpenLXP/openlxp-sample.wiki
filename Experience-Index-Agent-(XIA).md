## About

Experience Index Agents (XIAs) interact with specific Experience Source Repositories (XSRs) to extract, transform, and load operations for learning experience metadata.  Each XSR will have their own XIA, as XSRs have their own unique data schemas and APIs for retrieving metadata.  The common components of the XIA workflow are consolidated within an XIA package which can be found on [PyPI](https://pypi.org/project/openlxp-xia/) or [GitHub](https://github.com/OpenLXP/openlxp-xia).  The XIA workflow is E-V-T-V-L (Extract-Validate-Transform-Validate-Load).  Within the workflow, Extract is the only component that is unique between the XIAs.  The V-T-V-L steps can be performed by the XIA package if given the schemas.

1. `Extract`: Extracts learning experience metadata from the Experience Source Repository (XSR).

2. `Validate`: Compares extracted learning experience metadata against the configured source metadata reference schema stored in the Experience Schema Service (XSS).

3. `Transform`: Transforms extracted+validated source learning experience metadata to the configured target schema using the "XSR-to-Target" transformation map stored in the Experience Schema Service (XSS)

4. `Validate`: Compares transformed learning experience metadata against the configured target metadata reference schema stored in the Experience Schema Service (XSS).

5. `Load`: Pushes transformed and validated learning experience metadata to the target Experience Index Service (XIS) for further processing.

## Installation



## [Configuration](https://github.com/OpenLXP/openlxp-xia-sample#readme)
