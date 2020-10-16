This project has been designed to fit directly into a basic tensorflow setup. Its really easy to get started, just create a functional or sequential model and call `create_model` on it as demonstrated at bottom of README.





**Some miscellaneous points**

- You can compile and train a mlvtk model as you would a standard model. This includes using callbacks, and any other built in Tensorflow features. **if you find something that does not work please open an issue**

- Currently, subclassed models are not supported, however this is something I want to support in the future.

- There is an argument for `mlag.surface_plot()` called `return_traces`. If you wish to customize your plots but dont want to work directly with the pandas data frame (`mlag.loss_df`), set this argument to `True`. It will return plotly traces of the surface plot and scatter3d used for the optimizer path.

- The `ext` argument for `mlag.surface_plot()` is used to extend or calculate the bounds of alphas/betas. For example, `mlag.surface_plot(ext=1)` will create alphas/betas like so 
```python
self.alphas = np.linspace(
                self.xdir.min() - 1, self.xdir.max() + 1, num=50, dtype=np.float32
            )
self.betas = np.linspace(
                self.ydir.min() - 1, self.ydir.max() + 1, num=50, dtype=np.float32
            ) 
```
`ext` can take a numeric value, the string `'std'` to indicate standard deviation, or an arbitrary expression