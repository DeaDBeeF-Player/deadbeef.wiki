This is a minimal plugin which adds a widget to the GTK UI of DeaDBeeF. Use it as a starting point: rename everything called "yourwidget", and put your own widget in place of the label.

The code works with both GTK2 and GTK3, but each version needs its own build of the plugin, because the GTK2 and GTK3 UIs have different plugin IDs. `DDB_GTKUI_PLUGIN_ID` picks the right one, depending on the GTK version you compile with.

## Source code

Save this as `ddb_misc_yourwidget.c`:

```c
#include <stdint.h>
#include <stdlib.h>
#include <gtk/gtk.h>
#include <deadbeef/deadbeef.h>
#include <deadbeef/gtkui_api.h>

static DB_functions_t *deadbeef;
static ddb_gtkui_t *gtkui_plugin;

typedef struct {
    ddb_gtkui_widget_t base; // must be the first member
    GtkWidget *child;
} w_yourwidget_t;

// Called for every player event, such as DB_EV_SONGSTARTED.
// NOTE: this may be called from any thread, so don't call GTK functions directly from here, use g_idle_add.
static int
w_yourwidget_message (ddb_gtkui_widget_t *base, uint32_t id, uintptr_t ctx, uint32_t p1, uint32_t p2) {
    return 0;
}

// Called after the widget was created and added to its container
static void
w_yourwidget_init (ddb_gtkui_widget_t *base) {
}

// Free your own resources here. The GTK widgets and the structure itself are freed by the GTK UI.
static void
w_yourwidget_destroy (ddb_gtkui_widget_t *base) {
}

static void
on_configure_activate (GtkMenuItem *item, gpointer user_data) {
    w_yourwidget_t *w = user_data;
    gtk_label_set_text (GTK_LABEL (w->child), "Configured");
}

// Adds items to the context menu, which is shown in Design Mode
static void
w_yourwidget_initmenu (ddb_gtkui_widget_t *base, GtkWidget *menu) {
    GtkWidget *item = gtk_menu_item_new_with_mnemonic ("Configure my widget");
    gtk_widget_show (item);
    gtk_container_add (GTK_CONTAINER (menu), item);
    g_signal_connect (item, "activate", G_CALLBACK (on_configure_activate), base);
}

static ddb_gtkui_widget_t *
w_yourwidget_create (void) {
    w_yourwidget_t *w = calloc (1, sizeof (w_yourwidget_t));

    w->base.widget = gtk_event_box_new ();
    w->base.message = w_yourwidget_message;
    w->base.init = w_yourwidget_init;
    w->base.destroy = w_yourwidget_destroy;
    w->base.initmenu = w_yourwidget_initmenu;

    gtk_widget_set_can_focus (w->base.widget, FALSE);

    // Create your child widget here
    w->child = gtk_label_new ("Hello");
    gtk_widget_show (w->child);
    gtk_container_add (GTK_CONTAINER (w->base.widget), w->child);

    // Required for Design Mode
    gtkui_plugin->w_override_signals (w->base.widget, w);

    return &w->base;
}

static int
yourwidget_connect (void) {
    gtkui_plugin = (ddb_gtkui_t *)deadbeef->plug_get_for_id (DDB_GTKUI_PLUGIN_ID);
    if (!gtkui_plugin) {
        return -1;
    }
    gtkui_plugin->w_reg_widget ("Your widget", 0, w_yourwidget_create, "yourwidgetid", NULL);
    return 0;
}

static int
yourwidget_disconnect (void) {
    if (gtkui_plugin) {
        gtkui_plugin->w_unreg_widget ("yourwidgetid");
        gtkui_plugin = NULL;
    }
    return 0;
}

static DB_misc_t plugin = {
    DDB_REQUIRE_API_VERSION (1, 10)
    .plugin.type = DB_PLUGIN_MISC,
    .plugin.version_major = 1,
    .plugin.version_minor = 0,
    .plugin.id = "yourwidget",
    .plugin.name = "Your widget",
    .plugin.descr = "Adds your widget to the GTK UI",
    .plugin.copyright = "Your license",
    .plugin.website = "https://example.com",
    .plugin.connect = yourwidget_connect,
    .plugin.disconnect = yourwidget_disconnect,
};

// The name of this function must be the file name of the plugin without ".so", followed by "_load"
DB_plugin_t *
ddb_misc_yourwidget_load (DB_functions_t *api) {
    deadbeef = api;
    return DB_PLUGIN (&plugin);
}
```

## Building

For the GTK3 UI:

```
cc -std=c99 -shared -fPIC -O2 -o ddb_misc_yourwidget.so ddb_misc_yourwidget.c $(pkg-config --cflags --libs gtk+-3.0)
```

For the GTK2 UI, use `gtk+-2.0` instead of `gtk+-3.0`.

Copy the plugin to `~/.local/lib/deadbeef`, and restart the player. Then turn on Design Mode, and insert the widget from the context menu.

See also [[Developing your own plugin]].
