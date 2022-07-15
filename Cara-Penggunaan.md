## Prerequisite
0. Build system
1. Fully working `train.py`, sebagai retrainning script
2. Environment (docker image di Docker Hub or local) + azure library
3. Disimpan dalam Github repository atau menggunakan [template repo](https://github.com/hamzahmhmmd/MLflow-retrain/generate)


## Create MLproject file
MLproject file (seperti pada folder examples [automated-training/MLproject](https://github.com/danilhendrasr/automated-training/blob/main/examples/detectron2-retrain/MLproject)) - reference: [MLflow Projects documentation](https://mlflow.org/docs/latest/projects.html#mlproject-file)
1. Define docker image sebagai environment, seperti contoh
```
docker_env:
  image: training-container:detectron2 # just example
```

2. Definisikan retraining script as main entrypoint
```
entry_points:
  main: 
    command: "python train.py"
```

3. Definisikan parameters yang wajib ada untuk setiap projek sebagai child dari main, dan setiap parameter di passing as arguments pada `train.py`.
```
entry_points:
  main: 
    parameters:
      model_name : {type: string, default: "default"}
      experiment_name : {type: string, default: "default"}
      lower_is_better : {type: bool, default: False}
      primary_metric : {type: string, default: "mAP"}
      base_model : {type: string, default: "None"}
      dataset_repo  : {type: string, default: "not_used"}
    command: 
      "python train.py |
            --model_name {model_name} \
            --experiment_name {experiment_name} \
            --lower {lower_is_better} \
            --p_metric {primary_metric} \
            --base_model {base_model} \
            --dataset_repo {dataset_repo}"
```
- `model_name` adalah nama model yang akan didaftarkan di MLflow model registry
- `experiment_name` adalah nama project, sebgai pembeda dengan project lain
- `lower_is_better` adalah keterangan untuk kriteria `primary_metric` yang lebih baik
- `base_model` diisi dengan value *mlflow run id* yang digunakan sebagai base model,
- `dataset_repo` diisi dengan git uri dimana dataset dengan format DVC berada, [seperti repo ini](https://github.com/millenia911/vehicle-detection-timc.git)

## Import Wrapper Code
import wrapper code yang ada pada `utility.py` yang lokasinya berada pada directory `mypackage/` sehingga struktur projek seperti berikut
```
root dir
|- train.py
|- MLproject
|- mypackage
   |- utility.py
```

## Mengubah Sedikit `train.py`
1. Add MLflow
```
import mlflow

#! your training script
```
2. Catch parameters as arguments
```
from mypackage.prep_utils import data_and_model_prep
import argparse

parser = argparse.ArgumentParser()

parser.add_argument("--model_name", required=True,)
parser.add_argument("--lower", required=False,)
parser.add_argument("--p_metric", required=True,)
parser.add_argument("--base_model", required=True,)
parser.add_argument("--dataset_repo", required=True,)
args , _ = parser.parse_known_args()

base_model = args.base_model
dataset_repo = args.dataset_repo
model_name = args.model_name # String, model name
p_metric = args.p_metric # String, primary metric name
lower = args.lower # String, true of false
if lower is not None and lower.lower() == "false":
    lower = False
else:
    lower = True

#! your training script
```
3. Download the base model dan datasets
```
if base_model != "None":
    mlflow.artifacts.download_artifacts(run_id='base_model')
else:
    # your methods to download the base model

if dataset_repo != "not_used":
    data_and_model_prep(repo_url=dataset_repo, ds_origin="dvc_repo")
else:
    # your methods to download datasets

#! your training script
```
4. Log model
```
from mypackage import utility

#! your training script

client = mlflow.tracking.MlflowClient()
auto_compare_and_register(
  model=model_object,
  eval_metric=primary_metric_object,
  model_name=model_name, # String, model name
  lower=lower, # True or False
  p_metric=p_metric, # String, primary metric name
  client=client,
  mlflow_model=mlflow.models, # ref: https://mlflow.org/docs/latest/python_api/mlflow.models.html
)
```
5. Log parameters and metrics to tracking server
```
#! your training script

mlflow.log_param("param_name", "param_value")
#! add more params

mlflow.log_metric(p_metric,       metric1_object) # log primary object
mlflow.log_metric("metric_name2", metric1_object)
mlflow.log_metric("metric_name3", metric1_object)
#! add more metrics

mlflow.log_artifact("train.py")
#! add more files
```

## Menggunakan Hyperparameter Search (Opsional)
Untuk mengadopsi fitur ini ada beberapa perbedaan pada file `train.py`, tapi sebelum itu pastikan telah melakukan langkah-langkah diatas sebelumnya.
Perubahan tersebut berada sebelum training loop anda, seperti kode dibawah.
Contoh implementasi ada pada file [example ini](https://github.com/danilhendrasr/automated-training/blob/main/examples/sklearn-dummy-hyperparameter/train.py).

```
    from mypackage import utility
    
    mlflow.start_run(run_name="parent")
    param_parent = {}
    metric_parent = {"metric3": 0.0}
    
    list_param_alpha = [0.43, 0.82, 0.46]
    list_param_l1_ratio = [0.79, 0.73, 0.49]
    list_param = get_combination(list_param_alpha, list_param_l1_ratio)
    
    for i, param in enumerate(list_param):
        mlflow.start_run(run_name=f"child{i}", nested=True)
        
        alpha = param[0]
        l1_ratio = param[1]
        
        mlflow.log_param("alpha", alpha)
        mlflow.log_param("l1_ratio", l1_ratio)
        
        #! your training script 
```

## Hit API to Trigger Retraining
ini adalah contoh POST request ke mlflow retraining server (misal :5005)
1. Get GitHub repo URI, untuk public repo `https://git@github.com/user/repo_name.git` dan untuk private repo `https://{your_personal_access_token}@github.com/user/repo_name.git`
2. Send POST request ke `http://ip:5005/retrain` dengan body seperti contoh berikut 
```
{
  "experiment_name": "name_of_experiment",
  "git_uri": "https://git@github.com/user/repo_name.git",
  "MLproject_location": "path/to/MLproject/directoy",
  "commit_hash": "main",
  "dataset_uri": "", #optional
  "base_model" : ""  #optional # mlflow run id
}
```
3. Anda juga dapat menggunakan UI Swager untuk melakukan request secara manual, engan mengunjungi `http://ip:5005/docs`