Welcome to the tf wiki!
# build from source code
[url](https://www.tensorflow.org/install/install_sources)

## git
 git clone https://github.com/tensorflow/tensorflow 

## bazel
 echo "deb [arch=amd64] http://storage.googleapis.com/bazel-apt stable jdk1.8" | sudo tee /etc/apt/sources.list.d/bazel.list
 curl https://bazel.build/bazel-release.pub.gpg | sudo apt-key add -
 sudo apt-get update && sudo apt-get install bazel
 
## python
 sudo apt-get install python-numpy python-dev python-pip python-wheel

## install
 ./configure
 bazel build --config=opt _**--copt=-march=native **_//tensorflow/tools/pip_package:build_pip_package
 > bazel build -c opt --copt=-mavx --copt=-mavx2 --copt=-mfma --copt=-mfpmath=both --copt=-msse4.2 --config=cuda -k //tensorflow/tools/pip_package:build_pip_package
 bazel-bin/tensorflow/tools/pip_package/build_pip_package /tmp/tensorflow_pkg
 pip install /tmp/tensorflow_pkg/tensorflow-1.0.1-py2-none-any.whl

## validate
 import tensorflow as tf
 hello = tf.constant('Hello, TensorFlow!')
 sess = tf.Session()
 print(sess.run(hello))
