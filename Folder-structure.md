## Action in kitchen
* `dataset_name` (Recording) 
   * `video1.mp4`
   * `video2.mp4`
   * `video1` (unwrap)
       * `00000001.jpg`
       * `00000002.jpg`
       * ...
   * ...
   * `cam_ext_params.txt`
   * `cam_int_params.txt`
      

## Pose track:
* `dataset_name`
   * `annotations`
      * `train`, `val`, `test` (subsets). Each subset folder will contain a *.json file for each of the annotated sequences
   * `images`
      * `train`, `val`, `test` (same structure as in annotations) 
         * `name of the sequence`
            * `00000001.jpg` 
            * `00000002.jpg` 
