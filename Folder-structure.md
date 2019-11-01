## Data persistence 
The data of datasets and database is persisted in:
* /media/cvg_anno/569447f6-610a-41ef-872d-d1b76e2b4625/cvg_anno/datasets
* /media/cvg_anno/569447f6-610a-41ef-872d-d1b76e2b4625/cvg_anno/mongodb

Backups:
* /home/cvg_anno/Data/datasets/actions_in_kitchens/database_backups

## Export annotations
The annotations are stored in **cvg/datasets** in a json file  **dataset_name.json**

## Action in kitchen
* Dataset: https://drive.google.com/file/d/1YnPoxnwOMaGtST2brBoKHYY2zzZwNGev/view?usp=sharing
* dataset_name
   * poses
   * videos
      * camera00
      * camera00
      * ...
   * cameras
      * camera00.json
      * camera01.json
      * ...

(For more details about the folder data check [Folder content](https://github.com/Belberus/ThanosDidNothingWrong/wiki/Folder-content) wiki page)

## Pose track:
* Dataset: https://uni-bonn.sciebo.de/s/hiYXxFo27oyAwiL
* `dataset_name`
   * `annotations`
      * `train`, `val`, `test` (subsets). Each subset folder will contain a *.json file for each of the annotated sequences
   * `images`
      * `train`, `val`, `test` (same structure as in annotations) 
         * `name of the sequence`
            * `00000001.jpg` 
            * `00000002.jpg` 
