# Background

## MGI ATOPlex Platform

Reference: <https://en.mgi-tech.com/products/atoplex/>

![ATOPlex_Platform_Introduction](https://github.com/MGI-EU/Docker_Image_of_ATOPlex_Pipeline/blob/main/assets/ATOPlexPlatformIntroduction.png)

## MGI SARS-CoV-2 Detection Solution

Reference: <https://en.mgi-tech.com/products/solution/5/>

![MGI_SARS-CoV-2_Detection_Solution](https://github.com/MGI-EU/Docker_Image_of_ATOPlex_Pipeline/blob/main/assets/ATOPlex_SARS-CoV-2_Workflow.png)

# ATOPlex SARS-CoV-2 Analysis Pipeline

## Method Details

- Identification database:
    - SARS-CoV-2 sequence database
    - GAPDH gene database
    - Internal reference database

- Identification threshold (% of aligned read):
    - Positive (≥0.1%), 
    - Indetermination (0.05%-0.1%), 
    - Negative (<0.05%);


## Hardware Requirement

This evaluation is valid for our v1.0 Dockerfile.

![Hardware_Requirement_V1.0](https://github.com/MGI-EU/Docker_Image_of_ATOPlex_Pipeline/blob/main/assets/HardwareRequirement_V1.0.png)

## Time Consumption

![Time Consumption](https://github.com/MGI-EU/Docker_Image_of_ATOPlex_Pipeline/blob/main/assets/TimeConsumption.png)
