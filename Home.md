# Original Code Location

## Termite V1

This Termite fork comes from the original code:

- https://github.com/StanfordHCI/termite

Since then, other Termite versions have been created. However, due to the increasing number of dependencies and outdated necessary links to download and run, we decided to stick to the original one. The new termite is broken into two GitHub projects: visualization and server-side, as described in the [README](https://github.com/StanfordHCI/termite) where this project is forked from.

## Termite V2 

- [Visualization](https://github.com/uwdata/termite-visualizations)
- [Server](https://github.com/uwdata/termite-data-server)


For the reference article of this tool, see: http://vis.stanford.edu/files/2012-Termite-AVI.pdf

# Code Walkthrough  

## Execute.py 

```
--./execute.py --corpus-path <corpus_file> example_lda.cfg --model-path <any_path_for_model> --data-path <any_path_for_output>
```

**Objective 1: Inspect the main() function to find out which flags are activated when running the file using above command line**

The main function performs these steps:

**Argument Parsing**

1. parse all the arguments provided by user and ensures that a valid config file is being passed as an argument.
2. Reads in the default values from the config line
3. Checks if user has passed the optional arguments, if yes, it overrides the default values with these optional arguments values. 
4. runs the execute function of Execute class using final arguments values. 

**Logging**

5. execute function recheck the argument value to ensure these are NOT NONE and then enters these values along with current date and time in the logger info file. 

**Tokens**

6. It then triggers the execute function of Tokenize class from tokenize.py file, followed by the input corpus_format, corpus_path, data_path, tokenization where this tokenization is the default tokenization from the config file. (I will look further into this)
7. In case this tokenization is NONE, the execute functions set the tokenization value accordingly. 
8. It then reads the source corpus and writes a list of tokens as output. A folder called tokens gets created which contains this list file as tokens.txt

**STMT/Mallet**

9. The execute.py function then checks model_library and verifies if it's stmt or mallet ( I am not sure about the difference between two, I will look further into their difference and significance)
10. Depending on the value of model_library it runs the corresponding .sh file and passes the tokens.txt file. 
11. To be continued.. 

