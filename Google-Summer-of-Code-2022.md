# Google Summer of Code 2022

## How to apply for Google Summer of Code 2022


In order to work in any of our projects, it is strongly recommended having a basic understanding of Graph Neural Networks, TensorFlow, and a passion for education. However, candidates without this knowledge are still encouraged to apply.

Application process: 
1. Have a quick look at our project: https://ignnition.org/
2. Send an email to jordi.paillisse [@] upc.edu with:
    * Brief CV with contact information
    * Proposed project, either your own idea or one form the list below
    * Include a tentative timeline of your project according to the GSoC schedule

## GSoC Ideas List

### IGNNITION Library     
* **Description:** Contribute to the IGNNITION library with examples of popular GNN models [[Link](https://github.com/BNN-UPC/ignnition/tree/main/examples)]. The student will create a dataset and a GNN model with IGNNITION, and test its performance. The resulting model will be incorporated to the IGNNITION library.
* **Project Size:** 350h
* **Rating:** Easy
* **Preferred Skills:** Basic Python, basic machine learning knowledge, curiosity for new applications and use cases.
* **Expected Outcomes:** A new model for the IGNNITION Library 
* **Possible Mentors:** Jose Suarez (jose.suarez-varela@upc.edu), Jordi Paillisse (jordi.paillisse@upc.edu), Albert Cabellos (alberto.cabellos@upc.edu)

### TensorFlow v2.8 Update
* **Description:** Make all necessary modifications in order to support TensorFlow (TF) v2.8. Currently IGNNITION uses TF v2.6. In order to keep up with TF, this project requires analysing, listing and fixing all potential issues regarding this update. 
* **Project Size:** 350h
* **Rating:** Medium
* **Preferred Skills:** Medium-Advanced TensorFlow
* **Expected Outcomes:** Branch with TF v2.8
* **Possible Mentors:** Miquel Ferriol (miquel.ferriol@upc.edu), Jordi Paillisse (jordi.paillisse@upc.edu)

### Automatic TensorFlow normalization
* **Description:** Implement automatic feature normalization/standardization (e.g. min-max, z-score). The project consists in: (i) Including a configuration option to defining the type of normalization, (ii) Implementing at least two normalization functions, and (iii) testing and debugging the feature with the whole IGNNITION workflow.
* **Project Size:** 350h
* **Rating:** Medium
* **Preferred Skills:** TensorFlow, Neural Networks
* **Expected Outcomes:** Incorporate feature to the main branch 
* **Possible Mentors:** Miquel Ferriol (miquel.ferriol@upc.edu), Jose Suarez (jose.suarez-varela@upc.edu)

### Add Grid Search functionalities
* **Description:** Implement grid search to tune the different model hyperparameters defined by the user. This project consists in implementing a simple algorithm to test different hyperparameters of the training process and the neural network (learning reate, loss function, hidden units, etc), and select the combination with best performance. 
* **Project Size:** 350h
* **Rating:** Hard
* **Preferred Skills:** TensorFlow, Hyperparameter tuning
* **Expected Outcomes:** Create new branch with the feature and ready to merge
* **Possible Mentors:** Jose Suarez (jose.suarez-varela@upc.edu), Miquel Ferriol (miquel.ferriol@upc.edu)

### Usability improvements
* **Description:** This project aims to enhance user experience by adding several helpful features, for example: 
    * Add summaries and warnings at the end of each epoch. 
    * Save all parameters (training options, model, etc) to a file, then print the values for each experiment. 
    * Make it possible that `train_and_validate()` and `predict()` accept a list of files. 
* **Project Size:** 350h
* **Rating:** Medium
* **Preferred Skills:** TensorFlow, basic UI and logging tools
* **Expected Outcomes:** Successful integration with main branch 
* **Possible Mentors:** Jordi Paillisse (jordi.paillisse@upc.edu), Miquel Ferriol (miquel.ferriol@upc.edu)

