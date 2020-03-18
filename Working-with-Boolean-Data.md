# What was that randomized response thing again? No, really.
Working with boolean data 👍 ? Then you will probably want to use the randomized response mechanism (see rand-response.py in the master branch). First, format your csv file to be one column long with as many lines as you like. For each line, represent true as a 0 and false as a 1*. Then call `randrep(data, file_name)` where `data` is the file you're using (i.e. `open("test.csv", "r")`) with reading permissions and `file_name` is the directory to save the output in (i.e. `differentially_pivate_version_of_test.csv`.

*Your file should look something like this:
`test.csv`
```csv
1
0
1
1
0
you get the idea ...* 
```

# Check it out!

You can see a live demo by checking the test file at `rand-response-test.py` and downloading the test .csv file at `rr-test.py`. Have fun! Made with ❤️ 

***Don't actually include this in your file!**