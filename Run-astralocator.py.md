`rosbag play x_0_y_0_t_0.bag --loop`

`rosrun image_transport republish compressed in:=camera/image_raw _image_transport:=compressed raw out:=camera/image_raw/`

`python astralocation.py`