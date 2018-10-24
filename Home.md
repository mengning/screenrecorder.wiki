Welcome to the screenrecorder wiki!

* /fftools/ffmpeg.c
```
int main(int argc, char **argv)
    ret = ffmpeg_parse_options(argc, argv);
    current_time = ti = get_benchmark_time_stamps();
    if (transcode() < 0)
```
* /fftools/ffmpeg_opt.c
```
int ffmpeg_parse_options(int argc, char **argv)
  ret = open_files(&octx.groups[GROUP_INFILE], "input", open_input_file);
  ret = open_files(&octx.groups[GROUP_OUTFILE], "output", open_output_file);
  check_filter_outputs();
```