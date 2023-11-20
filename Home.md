Welcome to the infinigen wiki!

### Commonly used commands

```bash

python -m tools.manage_datagen_jobs --output_folder outputs/my_videos --num_scenes 500  --pipeline_config monocular_video cuda_te
rrain opengl_gt local_64GB  --cleanup big_files --warmup_sec 60000 --configs under_water.gin high_quality_terrain.gin -p compose_scene.fish_school_chance=1.0 -p compose_scene.corals
_chance=1.0 --pipeline_overrides LocalScheduleHandler.use_gpu=True


python -m tools.manage_datagen_jobs --output_folder outputs/my_videos --num_scenes 2  --pipeline_config monocular_video cuda_te
rrain opengl_gt local_128GB  --cleanup big_files --warmup_sec 60000 --configs under_water.gin high_quality_terrain.gin -p compose_scene.fish_school_chance=1.0 -p compose_scene.corals
_chance=1.0 --pipeline_overrides LocalScheduleHandler.use_gpu=True

```

This should give a 8 seconds video as `./worldgen/tools/pipeline_configs/data_schema/monocular_video.gin` has `iterate_scene_tasks.frame_range = [1, 192]` and it is using 24fps ([doc](https://github.com/princeton-vl/infinigen/blob/main/docs/ConfiguringInfinigen.md))