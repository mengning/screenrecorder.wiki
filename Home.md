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
* /fftools/ffmpeg.c
```
/*
 * The following code is the main loop of the file converter
 */
static int transcode(void)
/*
 * The following code is the main loop of the file converter
 */
static int transcode(void)
    ret = transcode_init();
    while (!received_sigterm) {
        ret = transcode_step();
static int transcode_init(void)
/**
 * Run a single step of transcoding.
 *
 * @return  0 for success, <0 for error
 */
static int transcode_step(void)
    ost = choose_output();
            ret = configure_filtergraph(ost->filter->graph);
            ret = init_output_stream(ost, error, sizeof(error));
        if ((ret = transcode_from_filter(ost->filter->graph, &ist)) < 0)
    ret = process_input(ist->file_index);

/*
 * Return
 * - 0 -- one packet was read and processed
 * - AVERROR(EAGAIN) -- no packets were available for selected file,
 *   this function should be called again
 * - AVERROR_EOF -- this function should not be called again
 */
static int process_input(int file_index)
    ret = get_input_packet(ifile, &pkt);
 process_input_packet(ist, &pkt, 0);

/* pkt = NULL means EOF (needed to flush decoder buffers) */
static int process_input_packet(InputStream *ist, const AVPacket *pkt, int no_eof)
```