[Full Article](https://docs.aws.amazon.com/ja_jp/mxnet/latest/dg/mxnet-on-ec2-instance-train.html)
### 下载并读取文件
```
import numpy as np
import os
import urllib.request
import gzip
import struct

def download_data(url, force_download=True): 
    '''
        Download the file from the given url and return the file name.
    '''
    fname = url.split("/")[-1]
    if force_download or not os.path.exists(fname):
        urllib.request.urlretrieve(url, fname)
    return fname

def read_data(label_url, image_url):
    '''
        Download labels (from the label_url) and images 
        (from the image_url). Load them into Numpy arrays (label and images).
        Example: label[0] corresponds to label of the image at image[0].
    '''
    with gzip.open(download_data(label_url)) as flbl:
        magic, num = struct.unpack(">II", flbl.read(8))
        label = np.fromstring(flbl.read(), dtype=np.int8)
    with gzip.open(download_data(image_url), 'rb') as fimg:
        magic, num, rows, cols = struct.unpack(">IIII", fimg.read(16))
        image = np.fromstring(fimg.read(), dtype=np.uint8).reshape(len(label), rows, cols)
    return (label, image)

'''
    Download MNIST 10k dataset. This is a 28x28 hand-written digit 
    images dataset with 60,000 samples.
    Download training data to train the model.
    Download validation data to test the model.
'''

path='http://yann.lecun.com/exdb/mnist/'
(train_lbl, train_img) = read_data(
    path+'train-labels-idx1-ubyte.gz', path+'train-images-idx3-ubyte.gz')
(val_lbl, val_img) = read_data(
    path+'t10k-labels-idx1-ubyte.gz', path+'t10k-images-idx3-ubyte.gz')
```
### 展示前十个文件
```
'''
    Plot 10 images in the training dataset. 
'''
%matplotlib inline
import matplotlib.pyplot as plt
for i in range(10):
    plt.subplot(1,10,i+1)
    plt.imshow(train_img[i], cmap='Greys_r')
    plt.axis('off')
plt.show()
print('label: %s' % (train_lbl[0:10],))
```
### 使用MXNet转化数据
```
'''
    Create MXNet data iterators to iterate through the training and 
    validation dataset. These iterators are used during both the training and testing.
'''
import mxnet as mx

def to4d(img):
    '''
        Convert a batch of images into 4D matrix (batch_size, num_channels, width, height).
        In this example, MNIST dataset is a collection of 28X28 grey scale images. 
        Grey scale images will have only one color channel.
    '''
    return img.reshape(img.shape[0], 1, 28, 28).astype(np.float32)/255

'''
    Prepare data iterators for training and validation.
    
    We use batches of 100 images for training and validation.
    We enable shuffling of data. This helps model to train faster.
'''
batch_size = 100
train_iter = mx.io.NDArrayIter(to4d(train_img), train_lbl, batch_size, shuffle=True)
val_iter = mx.io.NDArrayIter(to4d(val_img), val_lbl, batch_size)
```
### 使用MXNet训练
```
'''
    Define the neural network structure for training the model. 
    We use a fully connected multi layer perceptron (MLP) network.
'''

# Create a placeholder variable for the input data.
data = mx.sym.Variable('data')
# Flatten the data from 4-D shape (batch_size, num_channel, width, height) 
# into 2-D (batch_size, num_channel*width*height).
data = mx.sym.Flatten(data=data)

# The first fully-connected layer with relu activation function.
fc1  = mx.sym.FullyConnected(data=data, name='fc1', num_hidden=128)
act1 = mx.sym.Activation(data=fc1, name='relu1', act_type="relu")

# The second fully-connected layer with relu activation function.
fc2  = mx.sym.FullyConnected(data=act1, name='fc2', num_hidden = 64)
act2 = mx.sym.Activation(data=fc2, name='relu2', act_type="relu")

# The third fully-connected layer, note that the hidden size should be 10, 
# which is the number of unique digits (0-9).
fc3  = mx.sym.FullyConnected(data=act2, name='fc3', num_hidden=10)
# The softmax loss layer.
mlp  = mx.sym.SoftmaxOutput(data=fc3, name='softmax')

# We visualize the network structure with output size (the batch_size is ignored).
shape = {"data" : (batch_size, 1, 28, 28)}
mx.viz.plot_network(symbol=mlp, shape=shape)
```
### 开始训练并打印结果
```
import logging
logging.getLogger().setLevel(logging.DEBUG)

model = mx.mod.Module(
    symbol = mlp        # network structure
)
model.fit(
    train_iter,         # training data
    eval_data=val_iter, # validation data
    batch_end_callback = mx.callback.Speedometer(batch_size, 200),    # output progress for each 200 data batches
    num_epoch = 10,     # number of data passes for training 
    optimizer = 'sgd',
    optimizer_params=(('learning_rate', 0.1),)
)
```
### Test
```
'''
    Perform predictions on validation data with 10000 images.
'''

predictions = model.predict(eval_data=val_iter)

# Let us print an example prediction.

# Let us see what is the 8th image in our validation data is. 
# And check if our model predicts it correctly.
plt.imshow(val_img[7], cmap='Greys_r')
plt.axis('off')
plt.show()
prob = predictions[7].asnumpy()
print("Classified as %d with probability %f" %(prob.argmax(), max(prob)))
```