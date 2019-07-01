# PoseTrack

Annotations from the PoseTrack dataset are provided as .json files for each sequence individually. 

At top level, each .json file stores a dictionary with three elements:

 * images
 * annotations
  * categories

## The ‘images’ element

...is a list of described images in this file. The list must contain the information 
for all images referenced by a person description in the file. Each list element is a dictionary 
and contains fields: 
* `has_no_densepose`
* `is_labeled`, `file_name`
*  `nframes`, `frame_id`
*  `vid_id`
*  `id`. 

The file name refers to the original posetrack image, e.g.,
`images/val/023736_mpii_test/000000.jpg`.

**There should be a flag whether to load non_labeled images or not**
## The ‘annotations’ element

This is another list of dictionaries. Each item of the list describes one
detected person and is itself a dictionary. it has the following
fields:

* `image_id` (int, an image with a corresponding id must be in `images`),
* `track_id` (int, the track this person is performing; unique per frame),`
* `keypoints` (list of floats, length three times number of estimated keypoints
  in order x, y, v  for every point. The third value per keypoint indicates whether the joint is annotated v=1 or not v=0),
* `scores` (list of float, length number of estimated keypoints; can be ignored, **not written, not saved**.),
* `id`: (int, annotation_id)
* `bbox`: person bounding box
* `category_id`: always set to 1, can be ignored, **written, saved**
* `bbox_head`: head bounding box

### Anotation labels

Each Keypoint hat a state:
* `not visible / not annotated`: 0
* `occluded`: 1
* `visible`: 2

Each Bounding Box has a state: 
* `truncated`: 0 -> the entire person is not completely inside the bounding box
* `occluded`: 1 -> person is partially occluded
* `heavy occlusion`: 2 
* `visible`: 3

## The ‘categories’ element

The categories element must be a list containing precisely one item, describing
the person structure. The dictionary must contain a field
* `name`: `person`
* `keypoints`:  list of strings which must be [`nose`, `upper_neck`, `head_top`, `left_shoulder`,
`right_shoulder`, `left_elbow`, `right_elbow`, `left_wrist`, `right_wrist`,
`left_hip`, `right_hip`, `left_knee`, `right_knee`, `left_ankle`,
`right_ankle`]
* `id`: category_id, fixed
* `supercategory`: fixed
* `skeleton`: List of edges defining the skeleton structure. We might want to come up with a better structure

# Suplemental notes
Joint order in the annotation file:
nose, neck, head_top, l_ignore_kpt, r_ignore_kpt, l_shoulder, r_shoulder, l_elbow, r_elbow, l_wrist, r_wrist, l_hip, r_hip, l_knee, r_knee, l_ankle, r_ankle

For consistency with the mscoco api, we need to have 17 joints. For that reason we have two keypoints (l_ignore_kpt, r_ignore_kpt) which are set to (0, 0, 0) always





