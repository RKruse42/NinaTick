#Config.txt
TestName
["Amblyomma","Dermacentor","Ixodes"]   # classes
/path/to/train_dir
/path/to/val_dir
0.004   # learning rate
0.9     # momentum
10      # epochs - depends on number of images
32      # minibatch size - speed increase (maybe)
True    # class_weights
True    # save_model
True    # log

#Train AI model
python3 train_and_validate.py config.txt

#Run Confidence Thresholds
python "Confidence Thresholds/confidence_thresholding.py"

#Run AI model
mkdir -p ./testing_results
python3 predict.py ./testing ./testing_results my_model.keras
