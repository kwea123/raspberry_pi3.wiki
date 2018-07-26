import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.image as mpimg
import matplotlib.patches as patches
from sklearn.model_selection import train_test_split
import time
import tensorflow as tf
import cv2
import pickle

# common to all data
IMAGE_W = 1242
IMAGE_H = 375

DATA_PATH = '/root/data/tracking/'

# names, according to data description
COLUMN_NAMES = ['frame', 'track_id', 'type', 'truncated', 'occluded', 'alpha', 'bbox_left', 'bbox_top', 'bbox_right',
                  'bbox_bottom', 'height', 'width', 'length', 'pos_x', 'pos_y', 'pos_z', 'rot_y']

N_SEQUENCES = 21 # total 21 training sequences

from collections import defaultdict
id_position_dict = defaultdict(list) # key = obj_id, value = index appearance (e.g. 0:[10, 3, 5] means obj 0 is in id_and_images with id 10 and 3 and 5)
id_and_images = []
pos = 0

for sequence_id in range(N_SEQUENCES):
    df = pd.read_csv(DATA_PATH+'label_02/%04d.txt'%sequence_id, delim_whitespace=True, header=None)
    df.columns = COLUMN_NAMES
    
#     df = df[(df['track_id'] >= 0)] # remove DontCare objects and select only vehicles
#     df = df[(df['type']=='Van') | (df['type']=='Car') | (df['type']=='Truck') | (df['type']=='Tram')] # select vehicle only
    df = df[df['type']=='Pedestrian']
    df = df[df['occluded']<=0]
    
    if df.empty: # sequence_id==17 contains no vehicle
        continue
    sequence_length = df.iloc[-1]['frame']
    for frame in range(sequence_length):
        print('\r', sequence_id, frame, end='')
        img = mpimg.imread(DATA_PATH+'image_02/%04d/%06d.png'%(sequence_id, frame))
        df_frame = df[df['frame']==frame]
        objs_in_frame = np.array(df_frame[['track_id', 'bbox_left', 'bbox_top', 'bbox_right', 'bbox_bottom', 'rot_y']])
        for obj in objs_in_frame:
            obj_id = sequence_id*10000+int(obj[0]) # no sequence is > 10000 so it makes the id unique
            id_position_dict[obj_id] += [pos]
            pos += 1
            id_and_images += [(obj_id, img[int(obj[2]):int(obj[4]), int(obj[1]):int(obj[3])], obj[5])]

print(len(id_and_images)) # total number of images(patches)
print(pos)

with open('/root/data/tracking/id_and_images_pedestrian.pickle', 'wb') as f:
    pickle.dump(id_and_images, f)
    
with open('/root/data/tracking/id_position_dict_pedestrian.pickle', 'wb') as f:
    pickle.dump(id_position_dict, f)
    
# with open('/root/data/tracking/id_and_images_pedestrian.pickle', 'rb') as f:
#     id_and_images = pickle.load(f)
    
# with open('/root/data/tracking/id_position_dict_pedestrian.pickle', 'rb') as f:
#     id_position_dict = pickle.load(f)

img_ws = []
img_hs = []

for id_and_image in id_and_images:
    sequence_id, img, rot = id_and_image
    img_hs += [img.shape[0]]
    img_ws += [img.shape[1]]

plt.hist(img_ws, bins=50)
plt.show()

plt.hist(img_hs, bins=50)
plt.show()

import random

for id_and_image in random.sample(id_and_images, 10):
    obj_id, img, rot_y = id_and_image
    print(obj_id, rot_y)
    plt.imshow(img)
    plt.show()


import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.image as mpimg
import matplotlib.patches as patches
from sklearn.model_selection import train_test_split
import time
import tensorflow as tf
import cv2
import pickle
import random

# common to all data
IMAGE_W = 1242
IMAGE_H = 375

DATA_PATH = '/root/data/tracking/'

# names, according to data description
COLUMN_NAMES = ['frame', 'track_id', 'type', 'truncated', 'occluded', 'alpha', 'bbox_left', 'bbox_top', 'bbox_right',
                  'bbox_bottom', 'height', 'width', 'length', 'pos_x', 'pos_y', 'pos_z', 'rot_y']

N_SEQUENCES = 21 # total 21 training sequences

with open('/root/data/tracking/id_and_images_pedestrian.pickle', 'rb') as f:
    id_and_images = pickle.load(f)
    
with open('/root/data/tracking/id_position_dict_pedestrian.pickle', 'rb') as f:
    id_position_dict = pickle.load(f)
    
np.set_printoptions(precision=3)
np.set_printoptions(linewidth=150)
    
len(id_and_images) # total number of images(patches)
id_position_dict[10005][:10]

SIZE3 = (64, 64)

# images_resized1 = []
# images_resized2 = []
images_resized3 = []
rot_ys = []
ids = []

for id_and_image in id_and_images:
    obj_id, img, rot_y = id_and_image
#     img1 = cv2.resize(img, SIZE1)
#     img2 = cv2.resize(img, SIZE2)
    img3 = cv2.resize(img, SIZE3)
#     images_resized1 += [img1[np.newaxis, :]]
#     images_resized2 += [img2[np.newaxis, :]]
    images_resized3 += [img3[np.newaxis, :]]
    ids += [obj_id]
    rot_ys += [rot_y]
    
# images_resized1 = np.vstack(images_resized1)
# images_resized2 = np.vstack(images_resized2)
images_resized3 = np.vstack(images_resized3)
ids = np.vstack(ids)
rot_ys = np.vstack(rot_ys)

del id_and_images

print(images_resized3.shape)
print(ids.shape)
print(rot_ys.shape)

train_steps = 10000
batch_size = 64

def same_batch(x, same, batch_size):
    """
    Creates a batch that contains only positive or only negative pairs.
    x : the whole set, training or testing
    same : a boolean indicating the batch is positive or negative
    """
    img1_batch = []
    img2_batch = []
    rot1_batch = []
    rot2_batch = []
    img1 = np.random.choice(ids.flatten(), batch_size)
    if same:
        same_or_not = np.ones(batch_size)
    else:
        same_or_not = np.zeros(batch_size)
    img2 = np.random.choice(ids.flatten(), batch_size)
    for id in img1:
        pos = np.random.choice(id_position_dict[id], 1)
        img1_batch += [x[pos]]
        rot1_batch += [rot_ys[pos]]
    for id in np.where(same_or_not, img1, img2):
        pos = np.random.choice(id_position_dict[id], 1)
        img2_batch += [x[pos]]
        rot2_batch += [rot_ys[pos]]
    same_or_not += 0.01 * np.random.randn(batch_size) # make the label softer
    return np.concatenate(img1_batch), np.concatenate(img2_batch), same_or_not.reshape((batch_size, 1)), np.concatenate(rot1_batch), np.concatenate(rot2_batch)

def random_batch(x, batch_size):
    """
    Creates a batch that contains (almost) half positive half negative pairs.
    x : the whole set, training or testing
    """
    img1_batch = []
    img2_batch = []
    rot1_batch = []
    rot2_batch = []
    img1 = np.random.choice(ids.flatten(), batch_size)
    same_or_not = np.random.randint(2, size=(batch_size,))
    img2 = np.random.choice(ids.flatten(), batch_size)
    for id in img1:
        pos = np.random.choice(id_position_dict[id], 1)
        img1_batch += [x[pos]]
        rot1_batch += [rot_ys[pos]]
    for id in np.where(same_or_not, img1, img2):
        pos = np.random.choice(id_position_dict[id], 1)
        img2_batch += [x[pos]]
        rot2_batch += [rot_ys[pos]]
    return np.concatenate(img1_batch), np.concatenate(img2_batch), same_or_not.reshape((batch_size, 1)), np.concatenate(rot1_batch), np.concatenate(rot2_batch)

x_train = images_resized3
img1_batch, img2_batch, similarity_batch, rot1_batch, rot2_batch = same_batch(x_train, False, batch_size)

for i in range(5):
    fig = plt.figure()
    fig.add_subplot(1, 2, 1)
    plt.imshow(img1_batch[i])
    fig.add_subplot(1, 2, 2)
    plt.imshow(img2_batch[i])
    print(similarity_batch[i], rot1_batch[i], rot2_batch[i])
    plt.show()

learning_rate = 1e-4
n_final_conv = 512

def img_central(inputs):
    inputs_shape = tf.shape(inputs)
    h = tf.cast(tf.gather(inputs_shape, 1), tf.int32)
    w = tf.cast(tf.gather(inputs_shape, 2), tf.int32)
    start_h = tf.cast(tf.floor(tf.cast(h, tf.float32)/4), tf.int32)
    end_h = tf.cast(tf.floor(tf.cast(h, tf.float32)*3/4), tf.int32)
    start_w = tf.cast(tf.floor(tf.cast(w, tf.float32)/4), tf.int32)
    end_w = tf.cast(tf.floor(tf.cast(w, tf.float32)*3/4), tf.int32)
    return inputs[:, start_h:end_h, start_w:end_w, :]

def img_left_and_right(inputs):
#     inputs_shape = tf.shape(inputs)
#     w = tf.cast(tf.gather(inputs_shape, 2), tf.int32)
#     central_w = tf.cast(tf.floor(tf.cast(w, tf.float32)/2), tf.int32)
    return inputs[:, :, :32, :], inputs[:, :, 32:, :]

def img_top_and_bottom(inputs):
    return inputs[:, :32, :, :], inputs[:, 32:, :, :]

def cnn(inputs, reuse):
    
    def conv_layer(inputs, n_filters, activation, name):
        return tf.layers.conv2d(inputs, n_filters, [3, 3], padding='same', activation=activation, name=name, reuse=reuse)
    
    def max_pool2d(inputs):
        return tf.layers.max_pooling2d(inputs, pool_size=[2, 2], strides=2, padding='same')
    
    def fully_connected(inputs, n_outputs, name):
        return tf.layers.dense(inputs, n_outputs, tf.nn.relu, name=name, reuse=reuse)
    
    net = inputs
    net = conv_layer(net, 128, tf.nn.relu,'conv1')
    net = conv_layer(net, 128, tf.nn.relu,'conv2')
    net = max_pool2d(net)
    
    net = conv_layer(net, 192, tf.nn.relu,'conv3')
    net = conv_layer(net, 192, tf.nn.relu,'conv4')
    net = max_pool2d(net)
    
    net = conv_layer(net, 256, tf.nn.relu, 'conv5')
    net = conv_layer(net, 256, tf.nn.relu, 'conv6')
    net = conv_layer(net, 256, tf.nn.relu, 'conv7')
    img_features = conv_layer(net, n_final_conv, None, 'conv8')
    
    return img_features

def rot_net(inputs, reuse):
    
#     def spatial_pyramid_pool(inputs, dimensions):
        
#         def max_pool_2d_nxn_regions(inputs, n_outputs):
#             inputs_shape = tf.shape(inputs)
#             h = tf.cast(tf.gather(inputs_shape, 1), tf.int32)
#             w = tf.cast(tf.gather(inputs_shape, 2), tf.int32)
#             result = []
#             n = n_outputs
#             for row in range(n_outputs):
#                 for col in range(n_outputs):
#                     # start_h = floor(row / n * h)
#                     start_h = tf.cast(tf.floor(row/n * tf.cast(h, tf.float32)), tf.int32)
#                     # end_h = ceil((row + 1) / n * h)
#                     end_h = tf.cast(tf.ceil((row+1)/n * tf.cast(h, tf.float32)), tf.int32)
#                     # start_w = floor(col / n * w)
#                     start_w = tf.cast(tf.floor(col/n * tf.cast(w, tf.float32)), tf.int32)
#                     # end_w = ceil((col + 1) / n * w)
#                     end_w = tf.cast(tf.ceil((col+1)/n * tf.cast(w, tf.float32)), tf.int32)
#                     pooling_region = inputs[:, start_h:end_h, start_w:end_w, :]
#                     pool_result = tf.reduce_max(pooling_region, axis=(1, 2))
#                     result.append(pool_result)
#             return result
        
#         pool_list = []
#         for pool_dim in dimensions:
#             pool_list += max_pool_2d_nxn_regions(inputs, pool_dim)
#         return tf.concat(pool_list, 1)
    
#     spp = spatial_pyramid_pool(inputs, [6, 3, 2, 1])
    spp = tf.contrib.layers.flatten(inputs)
    return np.pi * tf.layers.dense(spp, 1, tf.nn.tanh, name='rot_y', reuse=reuse)

config = tf.ConfigProto()
config.gpu_options.allow_growth = True

tf.reset_default_graph()

sess = tf.Session(config=config)

img1_input = tf.placeholder(tf.float32, [None, 64, 64, 3], 'img1_input') # N1HWC
img2_input = tf.placeholder(tf.float32, [None, 64, 64, 3], 'img2_input') # N2HWC
similarity_input = tf.placeholder(tf.float32, [None, 1]) # 0 for different objects and 1 for same object
rot1_input = tf.placeholder(tf.float32, [None, 1], 'rot1_input')
rot2_input = tf.placeholder(tf.float32, [None, 1], 'rot2_input')

img1_downsample = tf.image.resize_images(img1_input, [32, 32])
img2_downsample = tf.image.resize_images(img2_input, [32, 32])
img1_central_crop = img_central(img1_input)
img2_central_crop = img_central(img2_input)

img1_downsample_features = cnn(img1_downsample, reuse=False)
img2_downsample_features = cnn(img2_downsample, reuse=True)
img1_central_features = cnn(img1_central_crop, reuse=True)
img2_central_features = cnn(img2_central_crop, reuse=True)

img1_features = tf.concat([img1_downsample_features, img1_central_features], axis=-1, name='img1_features')
img2_features = tf.concat([img2_downsample_features, img2_central_features], axis=-1, name='img2_features') # B, 8, 8, 1024

# img1_left, img1_right = img_left_and_right(img1_input)
# img2_left, img2_right = img_left_and_right(img2_input)

# img1_left_features = cnn(img1_left, reuse=False)
# img1_right_features = cnn(img1_right, reuse=True)
# img2_left_features = cnn(img2_left, reuse=True)
# img2_right_features = cnn(img2_right, reuse=True)

# img1_features = tf.concat([img1_left_features, img1_right_features], axis=-1, name='img1_features')
# img2_features = tf.concat([img2_left_features, img2_right_features], axis=-1, name='img2_features') # B, 4, 4, 1024

# img1_features = cnn(img1_input, reuse=False)
# img2_features = cnn(img2_input, reuse=True)

# img1_features = tf.identity(img1_features, name='img1_features')
# img2_features = tf.identity(img2_features, name='img2_features')
# img1_features = tf.concat([img1_top_features, img1_bottom_features], axis=-1, name='img1_features')
# img2_features = tf.concat([img2_top_features, img2_bottom_features], axis=-1, name='img2_features') # B, 4, 4, 1024

rot1 = rot_net(img1_features, reuse=False)
rot2 = rot_net(img2_features, reuse=True)

net_z = tf.transpose(img2_features, perm=[1,2,0,3])
net_x = tf.transpose(img1_features, perm=[1,2,0,3])
# z, x are [H, W, B, C]
Hz, Wz, B, C = tf.unstack(tf.shape(net_z))
Hx, Wx, Bx, Cx = tf.unstack(tf.shape(net_x))
net_z = tf.reshape(net_z, (Hz, Wz, B*C, 1))
net_x = tf.reshape(net_x, (1, Hx, Wx, B*C))
depthwise_conv2d = tf.nn.depthwise_conv2d(net_x, net_z, strides=[1,1,1,1], padding='VALID', name='depthwise_conv2d')
# final is [1, 1, 1, BC]
# depthwise_conv2d = tf.reduce_max(depthwise_conv2d, axis=(1, 2))
net_final = tf.reshape(depthwise_conv2d, (B, 2*n_final_conv))
# net_final = tf.layers.dense(net_final, 256)
net_final = tf.layers.dense(net_final, 1, name='similarity_predicted_logits')

similarity_predicted = tf.nn.sigmoid(net_final, name='similarity_predicted')

image_loss = tf.losses.sigmoid_cross_entropy(similarity_input, net_final)
rot_loss = tf.losses.mean_squared_error(rot1, rot1_input) + tf.losses.mean_squared_error(rot2, rot2_input)
image_train_op = tf.train.AdamOptimizer(learning_rate).minimize(image_loss)
rot_train_op = tf.train.AdamOptimizer(learning_rate).minimize(rot_loss)

sess.run(tf.global_variables_initializer())

saver = tf.train.Saver()

i_losses = []
r_losses = []
test_accuracy = []

train_steps = 10000

start_time = time.time()
for i in range(train_steps):
    img1_batch, img2_batch, similarity_batch, rot1_batch, rot2_batch = same_batch(x_train, i%2==0, batch_size)
    i_loss, r_loss, _, _ = sess.run([image_loss, rot_loss, image_train_op, rot_train_op], 
                                     {img1_input:img1_batch, img2_input:img2_batch,
                                      rot1_input:rot1_batch, rot2_input:rot2_batch,
                                      similarity_input: similarity_batch})
    i_losses += [i_loss]
    r_losses += [r_loss]
    if (i+1)%100 == 0:
        img1_batch, img2_batch, similarity_batch, rot1_batch, rot2_batch = random_batch(x_train, batch_size)
        similarity_predicted_batch = sess.run(similarity_predicted, {img1_input:img1_batch, img2_input:img2_batch})
        accuracy_batch = np.mean(np.rint(similarity_predicted_batch)==np.rint(similarity_batch))
        test_accuracy += [accuracy_batch]
        print("steps", i+1, "i_loss", i_loss, "r_loss", r_loss, "test_acc", accuracy_batch)
print()
print("Training time :", time.time()-start_time, "s")

saver.save(sess, 'model/conv2d_test_pedestrian.ckpt')
# saver.restore(sess, 'model/conv2d_test_pedestrian.ckpt')

img1_batch, img2_batch, similarity_batch, rot1_batch, rot2_batch = random_batch(x_train, batch_size)
similarity_predicted_batch, rot1_predicted_batch, rot2_predicted_batch = sess.run([similarity_predicted, rot1, rot2], {img1_input:img1_batch, img2_input:img2_batch})

for i in range(10):
    fig = plt.figure()
    fig.add_subplot(1, 2, 1)
    plt.imshow(img1_batch[i])
    fig.add_subplot(1, 2, 2)
    plt.imshow(img2_batch[i])
    print(rot1_batch[i], rot1_predicted_batch[i], rot2_batch[i], rot2_predicted_batch[i])
    print(similarity_predicted_batch[i], np.rint(similarity_batch[i]))
    plt.show()


from sklearn.metrics import confusion_matrix
import itertools

def plot_confusion_matrix(cm, classes,
                          normalize=False,
                          title='Confusion matrix',
                          cmap=plt.cm.Blues):
    """
    This function prints and plots the confusion matrix.
    Normalization can be applied by setting `normalize=True`.
    """
    if normalize:
        cm = cm.astype('float') / cm.sum(axis=1)[:, np.newaxis]

    plt.imshow(cm, interpolation='nearest', cmap=cmap)
    plt.title(title)
    plt.colorbar()
    tick_marks = np.arange(len(classes))
    plt.xticks(tick_marks, classes)
    plt.yticks(tick_marks, classes)

    fmt = '.2f' if normalize else 'd'
    thresh = cm.max() / 2.
    for i, j in itertools.product(range(cm.shape[0]), range(cm.shape[1])):
        plt.text(j, i, format(cm[i, j], fmt),
                 horizontalalignment="center",
                 color="white" if cm[i, j] > thresh else "black")

    plt.tight_layout()
    plt.ylabel('True label')
    plt.xlabel('Predicted label')
    
def compute_test_accuracy_function(test_size, thr=0.5): # We can define a threshold, not necessarily 0.5!!
    test_batch_size = 500
    n_iterations = test_size//test_batch_size
    similarity_list = []
    similarity_predicted_list = []
    for _ in range(n_iterations):
        img1_batch, img2_batch, similarity_batch, rot1_batch, rot2_batch = random_batch(x_train, test_batch_size)
        similarity_predicted_batch = sess.run(similarity_predicted, {img1_input:img1_batch, img2_input:img2_batch})
        similarity_predicted_batch[similarity_predicted_batch>thr] = 1
        similarity_predicted_batch[similarity_predicted_batch<=thr] = 0
        similarity_list += [np.rint(similarity_batch).flatten()]
        similarity_predicted_list += [similarity_predicted_batch.flatten()]
    return similarity_list, similarity_predicted_list

def compute_precision_recall_wrt_thr(test_size, step=0.1):
    """
    Computes precision and recall for [0, 1, step]
    """
    precisions = []
    recalls = []
    
    thr = 0
    while thr<1:
        true_similarity, predicted_similarity = compute_test_accuracy_function(test_size, thr)
        tn, fp, fn, tp = confusion_matrix(np.vstack(true_similarity).flatten(), np.vstack(predicted_similarity).flatten()).ravel()
        precisions += [tp/(tp+fp)]
        recalls += [tp/(tp+fn)]
        thr += step
    return precisions, recalls

test_size = 10000 # number of test pairs
thr = 0.5

true_similarity, predicted_similarity = compute_test_accuracy_function(test_size, thr)
cm = confusion_matrix(np.vstack(true_similarity).flatten(), np.vstack(predicted_similarity).flatten())

plot_confusion_matrix(cm, classes=[0, 1],
                      title='Similarity confusion matrix for threshold = %.2f'%thr)

tn, fp, fn, tp = cm.ravel()
print("Test on size :", test_size, "pairs")
print('Precision : %.4f'%(tp/(tp+fp)))
print('Recall : %.4f'%(tp/(tp+fn)))

precisions, recalls = compute_precision_recall_wrt_thr(test_size, step=0.05)
plt.xlabel('Recall')
plt.ylabel('Precision')
plt.plot(recalls, precisions, 'o-')