---Now Intel Caffe support pycaffe with multinode functionality. You can simply inject 2 lines of code into python code to support multinode. Here takes LeNet as an example.
For single node, the python code is:
```code
     ...
     solver = caffe.SGDSolver('examples/mnist/lenet_auto_solver.prototxt')
     ...
     for it in range(niter):
        solver.step(1)  # SGD by Caffe
        ...
```
To support multinode, you need to inject 2 lines of code to initialize MultiSync object as below:
```code
     ...
     solver = caffe.SGDSolver('examples/mnist/lenet_auto_solver.prototxt')
     sync = caffe.MultiSync(solver)
     sync.init()
     ...
     for it in range(niter):
        solver.step(1)  # SGD by Caffe
        ...
```
To achieve better performance, we recommend you move gradient update before forward like the code below:
```code
    # we need to call step once as test net used shared weights of train net
    solver.step(1)
    for it in range(niter):
        sync.solver.update_and_forward()
        sync.solver.clear_param_diffs()
        sync.solver.backward()
        solver.increment_iter()
```

```code
    ...
    solver = caffe.SGDSolver('examples/mnist/lenet_auto_solver.prototxt')
    sync = caffe.MultiSync(solver)
    sync.init()
    ...
    # we need to call step once as test net used shared weights of train net
    solver.step(1)
    for it in range(niter):
        solver.net.clear_param_diffs()
        solver.net.forward()
        solver.net.backward()
        solver.apply_update()
        solver.increment_iter()
        ...
```

