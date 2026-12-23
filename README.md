# Weather Report <br>
You can see the main code [view_code](weather-report.py)<br>
Data are in json-file [view_file](rdu-weather-history.json)<br>
<br>
<b>---INSTALLATION---</b><br>
<br>
You must have Python Interpretator 3.0 or above [Download Python](https://www.python.org/downloads/release/python-3120/)
1. Download files
2. Place these files in the same directory
3. Run python file
<br>
<b>---INFORMATION---</b><br>
<br>
This program displays several values (date, minimum temperature, maximum temperature, precipitation, south-to-north water diversion, and average daily wind speed) in entry fields.

There are < and > buttons, which allow viewing data for each date.

There are two modes: Search and Edit.

Search mode allows you to look up any date. To search, enter the desired date and press Enter, and the corresponding data will appear. If this date is not in the file or is entered incorrectly, an error window will appear. Additionally, in Search mode, all entry fields except the date field are not editable.

Edit mode allows you to modify any data, which is automatically saved after pressing Enter. If the data does not match the required format, an error window will appear.

There is a Hint button, where you can read additional information.
There is a combobox, where you can search through any data stored in the file.<br>
<img width="871" height="405" alt="Image" src="https://github.com/user-attachments/assets/9493e649-873a-4e4e-8bc2-2999ae3d2bfd" />
<br>
There is an Add button, which allows you to add new data. After pressing this button, a window appears where you can enter data into the appropriate fields.<br>
<img width="249" height="278" alt="Image" src="https://github.com/user-attachments/assets/caf39f37-3921-45e4-8455-f222b3aef8fe" />
<br>
There is a Statistics button, where you can view minimum temperature graphs for each year. To choose a year, just click the checkbox for the corresponding year.<br>
<br>
<img width="618" height="322" alt="Image" src="https://github.com/user-attachments/assets/e84aecf6-c75d-4b10-8df9-03e15cfd7ce0" />
<br>
Also, after using the program, the JSON file is updated.<br>
<br>
<b>---USED---</b><br>
<br>
-Tkinter<br>
-OOP<br>
