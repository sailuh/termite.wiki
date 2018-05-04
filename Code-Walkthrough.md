# Code Walkthrough  
	
# Pipeline

1. execute.py:                  Runs entire data processing pipeline and sets up client.
2. tokenize.py:		        Tokenize corpus
3. train_stmt/mallet.py:        Train model
4. compute_saliency.py:	        Compute term saliency
5. compute_similarity.py:       Compute term similarity
6. compute_seriation.py:	Seriates terms
7. prepare_data_for_client.py:	Generates datafiles for client
8. prepare_vis_for_client.py:	Copies necessary scripts for client

```
--./execute.py --corpus-path <corpus_file> example_lda.cfg --model-path <any_path_for_model> --data-path <any_path_for_output>
```
**Objective 1: Inspect the main() function to find out which flags are activated when running the file using above command line**

The main function performs these steps:

**Argument Parsing**

 * 1.1 [parse all the arguments provided by user and ensures that a valid config file is being passed as an argument.](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/execute.py#L102-L112)

 * 1.2 [Reads in the default values from the config line](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/execute.py#L124-L143)

 * 1.3 [Checks if user has passed the optional arguments, if yes, it overrides the default values with these optional arguments values.](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/execute.py#L146-L161)

 * 1.4 [Triggers the execute function of Execute class using final arguments values.](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/execute.py#L163)

**Logging**

 * 1.5 [execute function recheck the argument value to ensure these are NOT NONE and then enters these values along with current date and time in the logger info file.](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/execute.py#L48-L68)

**Tokens**

 * 1.6 [It then triggers the execute function of Tokenize class from tokenize.py file, followed by the input corpus_format, corpus_path, data_path, tokenization where this tokenization is the default tokenization from the config file. --I will look further into this](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/execute.py#L70-L71)

 * 2.1 [In case this tokenization is NONE, the execute functions set the tokenization value accordingly.](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/pipeline/tokenize.py#L36-L49)

 * 2.2 [It then reads the source corpus and writes a list of tokens as output. A folder called tokens gets created which contains this list file as tokens.txt](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/pipeline/tokenize.py#L72-L81)

**STMT/Mallet**

 * 1.7 The execute.py function then checks model_library and verifies if it's stmt or mallet-- I am not sure about the difference between two, I will look further into their differences and significance

 * 1.8 [Depending on the value of model_library it runs the corresponding .sh file and passes the tokens.txt file.](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/execute.py#L73-L80)

 * 3.1 [ The train_mallet.sh expects three arguments, input-file, output-path and num-topics](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/pipeline/train_mallet.sh#L3-L13)

 * 3.2 [It then creates the output folder.](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/pipeline/train_mallet.sh#L21-L23)

 * 3.3 [It then calls the mallet executable file which is inside the mallet-2.0.7/bin](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/pipeline/train_mallet.sh#L27)

 * 3.4 [The mallet model vectorize the token.txt file and store it in text.vector file](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/pipeline/train_mallet.sh#L28-L34)

 * 3.5 [The train-topic function of the mallet executable file is called to train the topic model from the imported data files. Here text.vector file act as the input.](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/pipeline/train_mallet.sh#L37)

 * 3.6 [Below output files are created by the mallet model using Hierarchical LDA model](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/pipeline/train_mallet.sh#L39-L43)

   * output.model
   * output-topic-keys.txt
   * topic-word-weights.txt
   * word-topic-counts.txt

 * 1.9 [The execute.py file then calls the import_mallet.execute function](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/execute.py#L80)

 * 3.7 [The import_mallet.execute function reads the output of the mallet executable file and evokes the extractTopicWordWeights function](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/pipeline/import_mallet.py#L28-L49)

 * 3.8 [The extractTopicWordWeights function reads the content of files and gives us below matrix](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/pipeline/import_mallet.py#L51-L85)

     * term_tpoic_matrix
     * term_index
     * topic_index

 * 3.9 [Similarly, stmt also expects three arguments, input-file, output-path and num-topics](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/pipeline/train_stmt.sh#L3-L15)

 * 3.10 [It loads lda-learn.scala file, this is the place where it connects with the lda algorithm and creates term-index, etc.](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/pipeline/train_stmt.sh#L21-L22)

 * 3.11 [Creates and extracts below files](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/pipeline/train_stmt.sh#L24-L42)
   * unpack topic-term-distribution.csv
   * Generate topic-index list
   * Copy term-index list
   * Extract doc-index list
   * Extract list of term frequencies

**Compute Saliency**

 * 1.10 [The execute.py runs ComputeSaliency.execute function and passes data path as an argument.](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/execute.py#L83-L84)

 * 4.1 [The data path should have term-topic probability distribution stored in 3 separate files:](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/pipeline/compute_saliency.py#L20-L23)
   * 'term-topic-matrix.txt'- It contains the entries of the matrix.
   * 'term-index.txt'- It contains the terms corresponding to the rows of the matrix.
   * 'topic-index.txt' contains the topic labels corresponding to the columns of the matrix.

 * 4.2 [It then computes topic info, term info and rank the results.](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/pipeline/compute_saliency.py#L59-L62)

 * 4.3.1 [It then writes the results into the disk](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/pipeline/compute_saliency.py#L64-L65)
 
 * 4.3.2 [The output is a list of term distinctiveness and saliency values. The output is term info and topic info files in json and txt format.](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/pipeline/compute_saliency.py#L25-L35)
    
**Compute Similarity**

 * 1.11 [The execute.py runs ComputeSimilarity.execute function and passes data path as an argument.](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/execute.py#L86-L87)

**Compute Seriation**
 * 1.12 [The execute.py runs ComputeSeriation.execute function and passes data path and number of seriated terms as arguments.](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/execute.py#L89-L90)

**Prepare Data** 

 * 1.13 [The execute.py runs PrepareDataForClient.execute function and passes data path as an argument.](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/execute.py#L92-L93)

**Prepare Visualization** 

 * 1.14 [The execute.py runs prepare_vis_for_client.sh which copies files necessary to run the client to the specified path’s public_html directory.](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/execute.py#L95-L97)

 * 8.1 Prepare_vis_for_client.sh performs below actions:
    * Navigates to public_html library
    * Copy the js and css file to this folder

## Output Folder Structure

The output folder structure, specified as a parameter when executing the code and on lines: 

 * [LDA Output Folder - Chosen inside the main output folder](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/example.cfg#L24)
 * [Main output folder](https://github.com/sailuh/termite/blob/62cfb58d29354915db2c3f9c726e2ef2a976d4c0/example.cfg#L38)

Has the following format:

```
├── model
│   ├── term-index.txt
│   ├── term-topic-matrix.txt
│   └── topic-index.txt
├── saliency
│   ├── term-info.json
│   ├── term-info.txt
│   ├── topic-info.json
│   └── topic-info.txt
├── similarity
│   └── combined-g2.txt
├── tokens
│   └── tokens.txt
└── topic-model
    ├── output-topic-keys.txt
    ├── output.model
    ├── text.vectors
    ├── topic-word-weights.txt
    └── word-topic-counts.txt
```