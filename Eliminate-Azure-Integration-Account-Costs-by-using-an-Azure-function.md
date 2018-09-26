# Introduction
LogicApps is currently considered one of the best tools to achieve integrations between systems, if not the best, and many partners/customers have been using it for different types of integrations especially the ones requiring file exchange including an element of file transformation as an intermediate stage before being imported to destination system. One of the approaches while using LogicApps to achieve such File-Transforming integrations is the use of Azure Integration Account.


As you may know, Azure Integration account would cost something in the range of 300USD/month providing basic resources up to (5 Schemas, 5 Maps in addition to Assemblies you can use to call .NET functionalities to manipulate file formats for instance. However, the requirement that some customers may have would not be up to the range of number of transactions covered by this approach, and thus, they might find themselves paying a lot of money for a small requirement. So customers, would start to contemplate the efficiency of using the Integration and might stop considering the use of LogicApps and divert their attention to a traditional way to achieve this integration, as simply the cost will not be sufficient compared to the value achieved.

![](https://github.com/faresamr/XmlTransformationUsingAzure/blob/master/Images/Transformation%201.png)

# Scenario
One of the projects I worked on faced the same situation, and nearly found that there is no value going down the approach of using Integration account, when I started to think that there should be a way to overcome this and achieve the requirement by following another workaround. 
 

Requirement from the customer didn’t need the full resources offered by Integration Account, and only required the use of Schemas, Maps and Assemblies, and that is basically the limitation behind the workaround I came up with after reconsidering every aspect of this integration, and will eventually eliminate the cost of the Integration Account, by simply using Azure Functions!

# Solution
Azure Function, allows you to consume transactions in the range of 400,000 GB-S/month ([Azure Function pricing](https://azure.microsoft.com/en-us/pricing/details/functions/)), and gives unlimited ability to consume maps, and have Assemblies replaced by using inline full-fledged .NET functions embedded within XSLT files, an illustration of this is presented in [XSLT map sample](https://github.com/faresamr/XmlTransformationUsingAzure/blob/master/Sample%20Data/XSL_WithFunction.xslt) 

	<msxsl:script language="C#" implements-prefix="helper">  
		<msxsl:using namespace="System" />
		<![CDATA[
			public string DateTimeFormat(string value,string inputFormat, string outputFormat)
			{
				DateTime tmp;
				if (DateTime.TryParseExact(value, inputFormat, System.Globalization.CultureInfo.InvariantCulture, System.Globalization.DateTimeStyles.None, out tmp))
					return tmp.ToString(outputFormat);
				else
					return null;
			}
		]]>
	</msxsl:script> 

as you can see, .NET function DateTimeFormat takes three string parameters, values, InputFormat, OutputFormat, and returns the output string in the format we want to use, of course the above trick will also open the door to utilize more complex .NET functionalities by simple reserving the functions inside an Azure Function and calling them by consuming HTTP requests.

The core for all this to work simply resides in the Azure function I created, requiring a JSON input which contains input file originating from the system we want to read those files from, and the map which we basically store in whatever storage media available (i.e. Google drive, OneDrive, on-Premise storage, etc), and that gives your LogicApps application the freedom to use as many maps as needed and from whatever storage supported.

![](https://github.com/faresamr/XmlTransformationUsingAzure/blob/master/Images/Transformation%202.png)


### Azure Function
This part is responsible for transforming XML document to the required document format based on the provided XSLT map.

        string xsl=data.xml;
        string input=data.xsl;
        string output = "";

        XDocument xmlTree = XDocument.Parse(Base64Decode(xsl));


        XDocument newTree = new XDocument();
        StringWriter sw = new StringWriter();
        XmlWriterSettings writerSettings = new XmlWriterSettings();
        writerSettings.ConformanceLevel = ConformanceLevel.Auto;
        using (XmlWriter writer = newTree.CreateWriter())//newTree.CreateWriter()
        {
            // Load the style sheet.  
            XslCompiledTransform xslt = new XslCompiledTransform();
            XsltSettings settings = new XsltSettings();
            settings.EnableScript = true;

            xslt.Load(XmlReader.Create(new StringReader(Base64Decode(input))),settings,null);

            // Execute the transform and output the results to a writer.  
            xslt.Transform(xmlTree.CreateReader(), writer);
        }

        output = Base64Encode(newTree.ToString());

The request body should be a JSON with following format


     {
        "xml":"- Input XML document -",

        "xsl":"- XSLT map -"
     }

Important note: all files required using this approach are needed to be in 64bit encoding.


To deploy the sample click [here](https://github.com/faresamr/XmlTransformationUsingAzure).
