# Creación de entornos en Anaconda Prompt

## Entorno Python 3.5

```bash
conda create -n cursoMLpy35 python=3.5 numpy matplotlib pandas
```

## Entorno Python 3.13 (necesario para los notebooks ipykernel a partir de python 3.8)
```bash
conda create -n cursoMLpy3_13 python=3.13 numpy matplotlib pandas ipykernel
```

```bash
conda activate cursoMLpy3_13
conda install scikit-learn
```