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

### Detailed time evaluation

samples used in the evaluation:

```Text
Sample1_1 14635996
Sample1_2 14635996
Sample2_1 13068500
Sample2_2 13068500
Sample3_1 18369280
Sample3_2 18369280
Sample4_1 26464592
Sample4_2 26464592
Sample5_1 39533092
Sample5_2 39533092
```

- In "8 sample" , we use the duplicate of the 4 samples.  
- 1 sample double size is Sample5, which is an concatenation of sample2 and sample4 
- All the tests have been provided with required memory and threads resource (3GB mem, 3 threads for each sample), users can use these information to estimate the time-consumption before analysis.

![TimeConsumptionEvaluation](https://github.com/MGI-EU/Docker_Image_of_ATOPlex_Pipeline/blob/main/assets/TimeConsumptionEvaluation.png)
