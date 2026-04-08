This is a Hierarchical Microstructure-Informed Constitutive Modeling framework for constructing data-driven elastoplastic constitutive models of composite structures, taking into account microstructural features and complex loading paths.

The files are organized into three folders, named a_Base_model, b_Finetuning, and c_Microstructure_effects.

(1) a_Base_model

The a_Base_model folder is used to construct the base models. It contains nine executable `.py` files.

Under the plane strain condition, the three files
a_model_explore_load11.py, a_model_explore_load13.py, and a_model_explore_load33.py
are used to train the stress–strain response models in the 11, 13, and 33 directions during the loading process.

The three files
b_model_explore_unload1_11.py, b_model_explore_unload1_13.py, and b_model_explore_unload1_33.py
are used to train the stress–strain response models in the three directions during the unloading process.

The three files
c_model_explore_unload2_11.py, c_model_explore_unload2_13.py, and c_model_explore_unload2_33.py
are used to train the stress–strain response models in the three directions during the reloading process.

The corresponding `.csv` files are the training datasets for these models. After training, each of the nine `.py` files generates a corresponding `.h5` file, which is the trained neural network model.

(2) b_Finetuning

The b_Finetuning folder is used for model fine-tuning so as to match different RVE models. This folder also contains nine executable `.py` files.

Under the plane strain condition, the three files
a_model_load_finetuning11.py, a_model_load_finetuning13.py, and a_model_load_finetuning33.py
are used to fine-tune the stress–strain response models in the 11, 13, and 33 directions during the loading process.

The three files
b_model_unload1_finetuning11.py, b_model_unload1_finetuning13.py, and b_model_unload1_finetuning33.py
are used to fine-tune the stress–strain response models in the three directions during the unloading process.

The three files
c_model_unload2_finetuning11.py, c_model_unload2_finetuning13.py, and c_model_unload2_finetuning33.py
are used to fine-tune the stress–strain response models in the three directions during the reloading process.

The corresponding `.csv` files are the training datasets for these fine-tuning models.

(3) c_Microstructure_effects

The c_Microstructure_effects folder is used to construct the mapping relationship between microstructural features and stress response sequences. This folder contains three executable `.py` files.

Under the plane strain condition, the three files
a_model_train_load11-2.py, a_model_train_load13-2.py, and a_model_train_load33-2.py
are used to train the microstructure feature–stress sequence response models in the 11, 13, and 33 directions.

The corresponding `.csv` files are the training datasets for these models.

