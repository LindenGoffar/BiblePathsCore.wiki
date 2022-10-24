# Generating a Quiz Template using JSON.

It is common for PBE teams to assign chapters to individual team members, and they often want to quiz their teams by balancing the questions evenly across team members. The PBE Quiz App uses randomization to try and accomplish a level of balance however this is often not as distributed as teams would like. This is where Quiz Templates come in and where advanced editing using JSON input becomes useful. 

## Create a Quiz Template. 
1. Login to the PBE Quiz App: https://biblepaths.net/PBE
2. Select "My Quiz Templates" and then "Add a Template" 
3. You will need to specify a "Name", a "Book or Book List" and a "Question Count" between 1 and 45 
4. From here you can specify the Book/Chapter combination you would like at each question. 

## Advanced Quiz Template generation. 
1. Scroll to the bottom of the "Configure Quiz Template" page and select "Advanced Editor"
2. You will need to populate the text box with a JSON string using the following format:
 
**Format:** [{"BookName":"<Book Name>","Chapter":3},...]

**Example:** [ {"BookName":"Hebrews","Chapter":3},
{"BookName":"1 Peter", "Chapter":2} ]

**Note:** 0 = "Random Chapter", 1000 = "SDA Bible Commentary"

3. Select "Apply Question Changes" to populate the question details above. 
4. Save your changes by selecting "Save Quiz Template" 

