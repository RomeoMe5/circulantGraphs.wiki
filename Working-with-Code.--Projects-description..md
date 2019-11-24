To work with the code, you will need to install Visual Studio (the 2017 and 2019 versions were used). If for some reason you do not want to use this IDE, the solution also opens in Visual Code, Rider, and other IDEs. The main requirement is support for the .Net Framework (or, with minor changes, the .Net Core).

The solution contains the following main projects:
* **Library **- the main project which contains the synthesis logic. It can be used with any .Net project;
* **Console **- a project to run synthesis on Windows with command tracking;
* **Validation **- a project for analyzing the results obtained from participants (who launched the application) to evaluate the spent processor time for synthesis and data collection.
In addition, there is an auxiliary project Benchmarks in which you can get the approximate synthesis time for a specified number of nodes and generators