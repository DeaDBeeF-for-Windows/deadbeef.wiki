# Introduction
### What does an output plugin has to do?
* An Output plugin accepts PCM input. What you want is to play it through some API like ALSA.
* You need to tell API which format of audio is being played and make sure it is supported by API
* You need to control stream status (pause/stop streaming when not playing any music) and be able to return it

In this tutorial I will use Portaudio as an example. It provides simple api which does not require any threading.

# Bare-bones
Don't worry if you don't understand this, we will go through it.
```#include <deadbeef.h>
static DB_output_t plugin;
DB_functions_t *deadbeef;

// put your functions here

DB_plugin_t *
outputplugin_load (DB_functions_t *api) {
    deadbeef = api;
    return DB_PLUGIN (&plugin);
}

static DB_output_t plugin = {
    .plugin.api_vmajor = 1,
    .plugin.api_vminor = 10,
    .plugin.version_major = 1,
    .plugin.version_minor = 0,
    .plugin.type = DB_PLUGIN_OUTPUT,
    .plugin.id = "outputplugin",
    .plugin.name = "Output plugin",
    .plugin.descr = "This is sample output plugin",
    .plugin.copyright = "Copyright (C) 2017 Nobody",
    .plugin.website = "localhost",
    .plugin.start = p_outputplugin_start,
    .plugin.stop = p_outputplugin_stop,
    .init = outputplugin_init,
    .free = outputplugin_free,
    .setformat = outputplugin_setformat,
    .play = outputplugin_play,
    .stop = outputplugin_stop,
    .pause = outputplugin_pause,
    .unpause = outputplugin_unpause,
    .state = outputplugin_get_state,
    .fmt = {.samplerate = 44100, .channels = 2, .bps = 16, .channelmask = DDB_SPEAKER_FRONT_LEFT | DDB_SPEAKER_FRONT_RIGHT}
};
```
First we add deadbeef header to access deadbeef functions.

`static DB_output_t plugin` is our plugin definition where we define values like plugin type, name etc. (we usually define them on the bottom of source file).

`DB_functions_t *deadbeef` is our pointer to deadbeef functions, so if we want to call `streamer_read()` we call it like `deadbeef->streamer_read()`. It is being set in `outputplugin_load()` function.

TODO: describe what each value in `DB_output_t` means

As you see most of values of plugin refer to functions which you don't have. And as you've guessed, you need to write them self ;) . Remember to change outputplugin to your plugin name.

# Functions

### p_outputplugin_start
This function is called as the plugin starts. Keep in mind that your plugin might be just loaded and not actually be used. If your API needs initialization this can be a good place to do it in this function. (A place to create mutex TODO: Mutex explanation/Appendix)

```
static int
p_portaudio_start (void) {
    mutex = deadbeef->mutex_create ();
    PaError err;
    err = Pa_Initialize ();
    if (err != paNoError) {
        trace ("Failed to initialize PortAudio. %s\n", Pa_GetErrorText(err));
        return -1;
    }
    return 0;
}
```
### p_outputplugin_stop
This function is called when the plugin shuts down. If you initializated API it would be good idea to terminate it here. (A place to free mutex TODO: Mutex explanation/Appendix)

```
static int
p_portaudio_stop (void) {
    deadbeef->mutex_free (mutex);
    PaError err;
    err = Pa_Terminate ();
    if (err != paNoError) {
        trace ("Failed to terminate PortAudio. %s\n", Pa_GetErrorText(err));
        return -1;
    }
    return 0;
}
```
### outputplugin_init

### outputplugin_free

### outputplugin_setformat

### outputplugin_play

### outputplugin_stop

### outputplugin_pause

### outputplugin_unpause

### outputplugin_get_state

### plugin.fmt

# _To be continued..._