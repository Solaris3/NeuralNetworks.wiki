
Notation: 
* Layer_Conv (#filters, filter size, initial weight)
* Layer_MaxPool((size of pooling)) 
* Layer_FullyCon(#neurons,initial weight)

     Layer_RGBtoYUV(),

     Layer_Conv(32,5,0.001),

     Layer_ReLU(),

     Layer_MaxPool((2,2)),

     Layer_BatchNorm(),

     Layer_Conv(64,5,0.001),

     Layer_ReLU(),

     Layer_MaxPool((2,2)),

     Layer_BatchNorm(),

     Layer_Conv(128,5,0.01),

     Layer_ReLU(),

     Layer_MaxPool((1,1)),

     Layer_FullyCon(512,0.05),

     Layer_SoftMax()

