# DP-700

## Pyspark Practice
Use docker to launch Jupyter Notebooks

``` shell
cd pyspark

docker run -it --rm \
  -p 8888:8888 -p 4040:4040 \
  -v "$PWD":/home/jovyan/work \
  quay.io/jupyter/pyspark-notebook
```
