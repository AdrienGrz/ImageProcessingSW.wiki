# Matrix computation with opencv C++

***

## initialize a mat object:

* small matrices, like kernels

`const static cv::Mat kernel_x = (cv::Mat_<double>(3,3,CV32F) << -1.0f, 0.0f, 1.0f, -1.0f, 0.0f, 1.0f, -1.0f, 0.0f, 1.0f)`

