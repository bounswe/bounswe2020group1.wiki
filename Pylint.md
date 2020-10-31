To create high-quality code as a team we decided to use [Pylint](https://www.pylint.org/) as a guide. High-quality code means:
* It does what it is supposed to do.
* It does not contain defects or problems.
* It is easy to read, maintain, and extend.

## Download Pylint  
**Mac OS X**  
`pip install pylint`  

**Windows**  
`pip install pylint`  

**Ubuntu**  
`sudo apt-get install pylint`  

## Run Pylint
`pylint fileName.py`  

After running the program file with Pylint you will get a full report.  
Check [How to run Pylint](https://www.mantidproject.org/How_to_run_Pylint) for more running options!

**An Example of the Report**  
![](https://www.google.com/url?sa=i&url=https%3A%2F%2Flaptrinhx.com%2Fusing-pylint-to-write-clean-python-code-403527271%2F&psig=AOvVaw2wxZ6eG2LJ8Ifb1m_t_Lmt&ust=1604231359116000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCODTkdbh3uwCFQAAAAAdAAAAABAW)

* [R]efactor for a “good practice” metric violation
* [C]onvention for coding standard violation
* [W]arning for stylistic problems, or minor programming issues
* [E]rror for important programming issues (i.e. most probably bug)
* [F]atal for errors which prevented further processing

For more information:  
[https://www.pylint.org/](https://www.pylint.org/)  
[https://realpython.com/python-code-quality/](https://realpython.com/python-code-quality/)