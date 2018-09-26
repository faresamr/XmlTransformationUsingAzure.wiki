This repository showcases how to transform XML documents using Azure function to reduce the cost of Integration Account.

## Some useful links 

The article [here](https://github.com/faresamr/XmlTransformationUsingAzure/wiki/Eliminate-Azure-Integration-Account-Costs-by-using-an-Azure-function) describes the process of how to use Azure Functions to transform XML documents.

The article [here](https://github.com/faresamr/XmlTransformationUsingAzure/wiki/How-to-deploy-the-Azure-function) describes how to deploy the ARM template to Azure.

## Repository structure

### Deployable ARM template 
1. Azure Function for transformation.
2. Sample LogicApp transforms XML document based on XSLT map through the Azure Function.

### Sample files 
1. Sample XSLT file to transform XML elements to attributes and change date time format.
2. Sample input file of purchase order.
3. Sample output file.
