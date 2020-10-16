There are four files which make up the functionality of this project: `create_model.py`, `Mlag.py`, `ModelVFunc.py`, and `ModelVSeq.py`. 



- `create_model.py` returns either `ModelVFunc` or `ModelVSeq` object. This function (`create_model`) is passed a Tensorflow functional or sequential model (henceforth known as _model) and returns a new model (henceforth known as model). The _model passed in does **not** need to be compiled, built, or trained, it just needs to be a `tf.keras.Sequential` or `tf.python.keras.engine.Functional` object, which are the types returned by the Sequential and Functional APIs respectively. 

- `ModelVFunc.py` is the class definition compatible with the Functional API.

- `ModelVSeq.py` is the class definition compatible with the Sequential API.

- `Mlag.py` is the class definition of `Mlag` which contains all the code needed to calculate the path of the optimizer, compile/fit, calculate loss surface using filter normalization, and visualize using plotly.


