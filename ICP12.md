# Task
Use the Raspberry Pi and Tenor Flow to do audio detection

# Screen Shots 
https://drive.google.com/file/d/1Z_EUAC_3_zGAp7k8r-xF3SEkI5HU0Iun/view?usp=sharing

# Code
 import sys, pandas, numpy, librosa from os import path

base = "/media/pi/USB DISK/UrbanSound8K"; metadata = pandas.read_csv(path.join(base, "metadata/UrbanSound8K.csv")) audio = path.join(base, "audio")

def get_mel_spectrogram(file, n_mels = 40): y, sr = librosa.load(file) y = librosa.util.normalize(y)

mel = librosa.feature.melspectrogram(y, sr = sr, n_mels = n_mels)
mel = librosa.amplitude_to_db(abs(mel))
return librosa.util.normalize(mel)
def pad(values, length): result = []

for i in range(len(values)):
    value = values[i]
    if (len(value[0]) < length):
        padding = length - len(value[0])
        left = padding // 2
        right = padding - left
        value = numpy.pad(value,
                          pad_width = ((0,0), (left, right)),
                          mode = "constant")
    result.append(value)
return result
features = [] labels = [] max_frames = 0

for i, row in metadata.iterrows(): file = path.join(audio, f"fold{row['fold']}", f"{row['slice_file_name']}") label = row["class"]

mels = get_mel_spectrogram(file)

features.append(mels)
labels.append(label)
max_frames = max(max_frames, mels.shape[1])

if (i % 100 == 0):
    print(f"processing {i} of {len(metadata)}")
features = pad(features, max_frames) numpy.save("data/features", numpy.array(features)) numpy.save("data/labels", numpy.array(labels))

import numpy, random, sklearn, pandas, math import matplotlib.pyplot as plt import tensorflow as tf from tensorflow import keras from os import path from tensorflow.keras.layers import BatchNormalization, Conv2D, Dense from tensorflow.keras.layers import GlobalAveragePooling2D, LeakyReLU from tensorflow.keras.layers import MaxPooling2D, SpatialDropout2D from tensorflow.keras.models import Sequential keras.backend.set_image_data_format("channels_last")

base = "/media/pi/USB DISK/UrbanSound8K"; metadata = pandas.read_csv(path.join(base, "metadata/UrbanSound8K.csv")) CLASSES = ["air_conditioner", "car_horn", "children_playing", "dog_bark", "drilling", "engine_idling", "gun_shot", "jackhammer", "siren", "street_music"]
# load data
features = numpy.load("data/features.npy") labels = numpy.load("data/labels.npy")
# Split into training + validation data sets
class Dataset: rows = 40 columns = 174 channels = 1 __onehot = {CLASSES[i]: numpy.array([1 if x == i else 0 for x in range(len(CLASSES))]) for i in range(len(CLASSES))}

def __init__(my, index):
    my.features = numpy.take(features, index, axis = 0)
    my.labels = numpy.take(labels, index, axis = 0)
    my.metadata = metadata.iloc[index]
    
    # one-hot encode
    my.labels = numpy.array(
        [Dataset.__onehot[label] for label in my.labels])
    
    # reshape to match input
    my.features = my.features.reshape(
        my.features.shape[0], Dataset.rows, Dataset.columns,
        Dataset.channels)
samples = len(metadata) indexes = list(range(samples)) random.shuffle(indexes)

split_offset = math.floor(samples * 80 / 100) training = Dataset(indexes[0:split_offset]) validation = Dataset(indexes[split_offset:samples])
# describe a model
model = Sequential([ Conv2D(filters = 32, kernel_size = (3, 3), kernel_regularizer = keras.regularizers.l2(0.0005), input_shape = (Dataset.rows, Dataset.columns, Dataset.channels)), LeakyReLU(alpha = 0.1), BatchNormalization(), SpatialDropout2D(0.07), Conv2D(filters = 32, kernel_size = (3, 3), kernel_regularizer = keras.regularizers.l2(0.0005)), LeakyReLU(alpha = 0.1), BatchNormalization(), MaxPooling2D(pool_size = (2, 2)), SpatialDropout2D(0.07), Conv2D(filters = 64, kernel_size = (3, 3), kernel_regularizer = keras.regularizers.l2(0.0005)), LeakyReLU(alpha = 0.1), BatchNormalization(), SpatialDropout2D(0.14), Conv2D(filters = 64, kernel_size = (3, 3), kernel_regularizer = keras.regularizers.l2(0.0005)), LeakyReLU(alpha = 0.1), BatchNormalization(), GlobalAveragePooling2D(), Dense(len(CLASSES), activation = "softmax") ])

if path.exists("data/network.hdf5"): model = keras.models.load_model("data/network.hdf5")

model.summary() model.compile(optimizer = "adam", loss = "categorical_crossentropy", metrics = ["accuracy"])
# train the model
checkpointer = keras.callbacks.ModelCheckpoint( filepath = "data/network.hdf5", verbose = 1, save_best_only = True)

history = model.fit(training.features, training.labels, batch_size = 16, epochs = 200, validation_split = 1 / 10, callbacks = [checkpointer], verbose = 1) from flask import Flask, request app = Flask(name)

def layout(body): return f"""

<title>Raspberry Pi Sound Recognizer</title> {body} """​@app.route("/") def index(): return layout("""
Select sound sample (up to 4 seconds long):
""")​# load neural network model import numpy, librosa from tensorflow import keras keras.backend.set_image_data_format("channels_last")​model = keras.models.load_model("data/network.hdf5") model.compile(optimizer = "adam", loss = "categorical_crossentropy", metrics = ["accuracy"])​CLASSES = ["air_conditioner", "car_horn", "children_playing", "dog_bark", "drilling", "engine_idling", "gun_shot", "jackhammer", "siren", "street_music"]​@app.route("/recognize", methods=["POST"]) def recognize(): def get_mel_spectrogram(file, n_mels = 40): y, sr = librosa.load(file) y = librosa.util.normalize(y)
    mel = librosa.feature.melspectrogram(y, sr = sr, n_mels = n_mels)
    mel = librosa.amplitude_to_db(abs(mel))
    return librosa.util.normalize(mel)
    
def pad(values, length = 174):
    if (len(values) >= length):
        return values
    
    padding = length - values.shape[1]
    left = padding // 2
    right = padding - left
    return numpy.pad(values,
                     pad_width = ((0,0), (left, right)),
                     mode = "constant")

# turn sound into a spectrogram
mels = pad(get_mel_spectrogram(request.files["sound"]))

# reshape to match model inputs
mels = mels.reshape(1, 40, 174, 1)

# predict sound type using model then sort by confidence
labels = model.predict(mels)
labels = [[CLASSES[i], labels[0, i] * 100] for i in range(len(labels[0]))]
labels.sort(key = lambda label: -label[1])

return layout(f"""
{"".join(["".join(("", f"", f"", "")) for label in labels])}
# Video
https://www.youtube.com/watch?v=X5kx1YqdOvU
# References
Audio dataset: https://urbansounddataset.weebly.com/urbansound8k.html
(Log-Mel Spectrograms) Machine Learning Model referenced from https://github.com/GorillaBus/urban-audio-classifier
Keras: https://keras.io/api/models/model_training_apis/
Keras: https://keras.io/api/preprocessing/