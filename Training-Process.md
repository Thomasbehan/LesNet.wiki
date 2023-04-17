The training process for the SkinCancerDetector model consists of several steps, including downloading and preprocessing the data, building the model, training the model, evaluating the model, and saving the model.

## Downloading Data
The data is downloaded using the DataScraper class from the skinvestigatorai.core.data_scraper module. If the training data is not already downloaded, the script will download the images and organize them into directories for training, validation, and testing.
```python
if not os.path.exists(train_dir):
    print('Downloading data...')
    downloader = DataScraper()
    downloader.download_images(-1)
    print('Done downloading data')
```

## Preprocessing Data
The SkinCancerDetector class is used to preprocess the data, which includes rescaling the images and applying data augmentation techniques. The preprocessed data is then organized into ImageDataGenerators for training, validation, and testing.
```python
detector = SkinCancerDetector(train_dir, val_dir, test_dir)
train_generator, val_generator, test_datagen = detector.preprocess_data()
```

## Building the Model
The model is built using the build_model() method of the SkinCancerDetector class. The number of classes is determined from the training data generator.
```python
detector.build_model(num_classes=len(train_generator.class_indices))
```

## Training the Model
The model is trained using the train_model() method of the SkinCancerDetector class. The method takes the training and validation data generators as inputs and uses callback functions for TensorBoard, learning rate reduction, model checkpointing, and early stopping.
```python
detector.train_model(train_generator, val_generator)
```

## Evaluating the Model
The model's performance is evaluated using the evaluate_model() method of the SkinCancerDetector class. The method takes the testing data generator as input and calculates the test accuracy.
```python
detector.evaluate_model(test_datagen)
```

## Saving the Model
The trained model is saved as an H5 file using the save_model() method of the SkinCancerDetector class.
```python
detector.save_model(filename)
```
