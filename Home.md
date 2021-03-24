In this assignment, I have learned building an ontology based visual application using Protege. 

Based on the below steps, I have created Ontology.                   
In the Entities tab we have a class called 'thing' which is superclass of everything.                                   
In this i have added three classes college, Computer, Person and have also added 7 subclasses in it.

Object Properties are used to link one entity to another entity.
I have created object properties hasparent, isastudent, haskeyboard and are used to link entities.

Data Properties are used to link entity to XML schema datatype and i have created memory datatype and it intersects with Computer and has range byte.

As per the above steps, I have got below ontology visualization.

![](https://github.com/AdityaPrasadYarlagadda/KdM-ICP7/blob/main/Documents/image1.PNG)

**Predicate**: As the per ontology above for example if we have statement "Ram attends the college" , Here 'attends the' is Predicate.

**Triplets**: It defines in the form subject, Predicate, Object.                         
As per the above example ram is subject, attends is predicate, college is object.


I have also executed below query Using SPARQL
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>                     
PREFIX owl: <http://www.w3.org/2002/07/owl#>                
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>                                           
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>                             
PREFIX onturi:<http://www.semanticweb.org/adity/ontologies/2021/2/untitled-ontology-12#>             
SELECT ?subject                             
	WHERE { ?subject onturi:isastudent onturi:attend }      

In this it list all entities that 'isastudent attend' and got below output.

![](https://github.com/AdityaPrasadYarlagadda/KdM-ICP7/blob/main/Documents/image2.PNG)


[Webvowl](http://www.visualdataweb.de/webvowl/#file=aditya-icp7.owl)

[Github](https://github.com/AdityaPrasadYarlagadda/KdM-ICP7)
          