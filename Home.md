Welcome to the UE4SensorFusion wiki!

## Smoothing

At the moment every bone carries its own exchangeable filter object. The default filter is a so called [one-euro filter](https://hal.inria.fr/hal-00670496/file/CHI2012-casiez.pdf) [1].


## Fusion (WIP)

The fusion workflow follows this steps: 

1. read sensor specific data 
2. preprocess data 
3. save back to registry
4. integrate data from different sources
5. transform coordinate space accordingly 
6. bind to specific skeleton

![Visualized data flow](https://github.com/helpsterTee/ue4-sensorfusion/blob/master/Plugins/SensorFusion/Docs/SensorFusion%20Dataflow.png)

## References

[1] Géry  Casiez,  Nicolas  Roussel,  Daniel  Vogel. 1€ Filter: A Simple Speed-based Low-pass Filter for Noisy Input in Interactive Systems. CHI'12, the 30th Conference on Human Factors in Computing Systems, May 2012, Austin, United States. ACM, pp.2527-2530, 2012 ,<10.1145/2207676.2208639>. <hal-00670496>