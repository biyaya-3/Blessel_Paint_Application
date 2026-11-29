![Uploading Paint.jpg…]()
# Blessel_Paint_Application
#This Python tkinter script creates a desktop paint app ("My Paint") with a brush, eraser, shape tools with live previews, color presets or custom pickers, adjustable brush size from 1 to 100, and a 25-step undo stack. It also supports a fill toggle for shapes and a confirmation prompt for clearing the canvas
import tkinter as tk
from tkinter import colorchooser, messagebox

BG_COLOR = "lightblue"  
PANEL_COLOR = "#558ac7" 
BUTTON_COLOR = "#829fff"  
HOVER_COLOR = "sandybrown"
TEXT_COLOR = "black"      
FONT_MAIN = ("Arial", 9, "bold")

CANVAS_WIDTH = 900
CANVAS_HEIGHT = 550
CANVAS_BG = "lightblue"
MAX_UNDO = 25

QUICK_COLORS = [
    ("Black", "black"),
    ("Red", "red"),
    ("Blue", "blue"),
    ("Green", "green"),
    ("Yellow", "yellow"),
    ("Purple", "purple"),
]

PENCIL_BITMAP = """
static unsigned char pencil_bits[] = {
   0x00, 0x0e, 0x00, 0x1f, 0x80, 0x3b, 0xc0, 0x71, 0xe0, 0xe0, 0x70, 0xc0,
   0x38, 0x80, 0x1c, 0x00, 0x0e, 0x00, 0x07, 0x00, 0x03, 0x80, 0x01, 0xc0,
   0x00, 0xe0, 0x00, 0x70, 0x00, 0x38, 0x00, 0x18 };
"""

PENCIL_MASK = """
static unsigned char pencil_mask_bits[] = {
   0x00, 0x1f, 0x80, 0x3f, 0xc0, 0x7f, 0xe0, 0xff, 0xf0, 0xff, 0xf8, 0xe0,
   0x7c, 0xc0, 0x3e, 0x80, 0x1f, 0x00, 0x0f, 0x80, 0x07, 0xc0, 0x03, 0xe0,
   0x01, 0xf0, 0x00, 0xf8, 0x00, 0x7c, 0x00, 0x3c };
"""

root = tk.Tk()
root.title("Blessel Mae Mondoy BSIS 3-A (My Paint)")
root.geometry("1060x740")
root.configure(bg=BG_COLOR)

try:
    custom_pencil_cursor = (
        "@/tmp/tk_pencil.xbm",
        "#000000",
    )
    with open("/tmp/tk_pencil.xbm", "w", encoding="utf-8") as f:
        f.write(PENCIL_BITMAP)
except OSError:
    custom_pencil_cursor = "cross"


def apply_pencil_cursor(target_canvas):
    try:
        target_canvas.config(cursor="pencil")
        target_canvas.update_idletasks()
        if target_canvas.cget("cursor") != "pencil":
            target_canvas.config(cursor=custom_pencil_cursor)
    except tk.TclError:
        target_canvas.config(cursor=custom_pencil_cursor)


canvas_frame = tk.Frame(root, bg=BUTTON_COLOR, padx=4, pady=4)
canvas_frame.pack(padx=20, pady=12)

canvas = tk.Canvas(
    canvas_frame,
    width=CANVAS_WIDTH,
    height=CANVAS_HEIGHT,
    bg="#fac491",
    cursor="pencil",
    highlightthickness=0,
)
apply_pencil_cursor(canvas)
canvas.pack()

undo_stack = []
current_action_items = []

current_color = "black"
brush_size = 2
tool = "brush"
fill_shapes = False
start_x = start_y = None
last_x = last_y = None
preview_shape = None


def update_tool_cursor():
    if tool == "eraser":
        canvas.config(cursor="dotbox")
    else:
        apply_pencil_cursor(canvas)


def push_undo(action_items):
    if not action_items:
        return
    undo_stack.append(action_items)
    if len(undo_stack) > MAX_UNDO:
        undo_stack.pop(0)


def undo_action():
    global preview_shape
    if preview_shape is not None:
        canvas.delete(preview_shape)
        preview_shape = None
    if not undo_stack:
        return

    last_items = undo_stack.pop()
    for item_id in last_items:
        canvas.delete(item_id)


def set_color(hex_or_name):
    global current_color, tool
    current_color = hex_or_name
    tool = "brush"
    update_tool_cursor()
    try:
        color_button.config(bg=current_color)
    except tk.TclError:
        pass


def choose_color():
    selected = colorchooser.askcolor(title="Choose a color", color=current_color)
    if selected[1] is not None:
        set_color(selected[1])


def set_tool(selected_tool):
    global tool
    tool = selected_tool
    update_tool_cursor()


def toggle_fill():
    global fill_shapes
    fill_shapes = not fill_shapes
    fill_button.config(text=f"Fill: {'On' if fill_shapes else 'Off'}")


def change_brush_size(value):
    global brush_size
    brush_size = int(float(value))


def triangle_points(x0, y0, x1, y1):
    apex_x = (x0 + x1) // 2
    return [(apex_x, y0), (x0, y1), (x1, y1)]


def start_drawing(event):
    global last_x, last_y, start_x, start_y, current_action_items
    current_action_items = []
    last_x, last_y = event.x, event.y
    start_x, start_y = event.x, event.y


def draw_motion(event):
    global last_x, last_y
    color = CANVAS_BG if tool == "eraser" else current_color
    if tool in ("brush", "eraser"):
        seg_id = canvas.create_line(
            last_x,
            last_y,
            event.x,
            event.y,
            fill=color,
            width=brush_size,
            capstyle=tk.ROUND,
            smooth=True,
        )
        current_action_items.append(seg_id)

        radius = brush_size / 2
        cap_id = canvas.create_oval(
            event.x - radius,
            event.y - radius,
            event.x + radius,
            event.y + radius,
            fill=color,
            outline=color,
        )
        current_action_items.append(cap_id)
        last_x, last_y = event.x, event.y
    else:
        preview_shape_drawing(event)


def preview_shape_drawing(event):
    global preview_shape
    if preview_shape is not None:
        canvas.delete(preview_shape)

    shape_fill = current_color if fill_shapes else ""

    if tool == "line":
        preview_shape = canvas.create_line(
            start_x, start_y, event.x, event.y,
            fill=current_color, width=brush_size, capstyle=tk.ROUND,
        )
    elif tool == "rectangle":
        preview_shape = canvas.create_rectangle(
            start_x, start_y, event.x, event.y,
            outline=current_color, fill=shape_fill, width=brush_size,
        )
    elif tool == "oval":
        preview_shape = canvas.create_oval(
            start_x, start_y, event.x, event.y,
            outline=current_color, fill=shape_fill, width=brush_size,
        )
    elif tool == "triangle":
        pts = triangle_points(start_x, start_y, event.x, event.y)
        preview_shape = canvas.create_polygon(
            pts, outline=current_color, fill=shape_fill, width=brush_size,
        )


def finish_drawing(event):
    global preview_shape, current_action_items
    shape_fill = current_color if fill_shapes else ""

    if tool in ("brush", "eraser"):
        push_undo(current_action_items)
        current_action_items = []
        return

    if preview_shape is not None:
        canvas.delete(preview_shape)
        preview_shape = None

    shape_id = None
    if tool == "line":
        shape_id = canvas.create_line(
            start_x, start_y, event.x, event.y,
            fill=current_color, width=brush_size, capstyle=tk.ROUND,
        )
    elif tool == "rectangle":
        shape_id = canvas.create_rectangle(
            start_x, start_y, event.x, event.y,
            outline=current_color, fill=shape_fill, width=brush_size,
        )
    elif tool == "oval":
        shape_id = canvas.create_oval(
            start_x, start_y, event.x, event.y,
            outline=current_color, fill=shape_fill, width=brush_size,
        )
    elif tool == "triangle":
        pts = triangle_points(start_x, start_y, event.x, event.y)
        shape_id = canvas.create_polygon(
            pts, outline=current_color, fill=shape_fill, width=brush_size,
        )

    if shape_id is not None:
        push_undo([shape_id])


def clear_canvas():
    global preview_shape
    confirmed = messagebox.askyesno(
        "Confirm Clear",
        "Are you sure you want to clear the canvas?",
    )
    if not confirmed:
        return
    if preview_shape is not None:
        canvas.delete(preview_shape)
        preview_shape = None

    all_items = list(canvas.find_all())
    if all_items:
        push_undo(all_items)
        for item_id in all_items:
            canvas.itemconfigure(item_id, state="hidden")


def make_button(parent, text, command, bg=BUTTON_COLOR, fg=TEXT_COLOR, padx=8):
    return tk.Button(
        parent,
        text=text,
        command=command,
        bg=bg,
        fg=fg,
        activebackground=HOVER_COLOR,
        activeforeground=fg,
        font=FONT_MAIN,
        relief="flat",
        padx=padx,
        pady=4,
        cursor="hand2",
    )

toolbar = tk.Frame(root, bg=PANEL_COLOR, padx=10, pady=6)
toolbar.pack(pady=(4, 2))

color_button = make_button(toolbar, "Choose Color", choose_color)
color_button.pack(side="left", padx=3)

make_button(toolbar, "Brush", lambda: set_tool("brush")).pack(side="left", padx=3)
make_button(toolbar, "Eraser", lambda: set_tool("eraser")).pack(side="left", padx=3)
make_button(toolbar, "Line", lambda: set_tool("line")).pack(side="left", padx=3)
make_button(toolbar, "Rectangle", lambda: set_tool("rectangle")).pack(side="left", padx=3)
make_button(toolbar, "Oval", lambda: set_tool("oval")).pack(side="left", padx=3)
make_button(toolbar, "Triangle", lambda: set_tool("triangle")).pack(side="left", padx=3)

fill_button = make_button(toolbar, "Fill: Off", toggle_fill)
fill_button.pack(side="left", padx=3)

tk.Label(
    toolbar, text="Brush Size:", bg=PANEL_COLOR, fg=TEXT_COLOR, font=FONT_MAIN 
).pack(side="left", padx=(8, 2))

size_slider = tk.Scale(
    toolbar,
    from_=1,
    to=100,
    orient="horizontal",
    command=change_brush_size,
    length=120,
    bg=PANEL_COLOR,
    fg=TEXT_COLOR,
    troughcolor=BUTTON_COLOR,
    highlightthickness=4,
    font=("Times New Roman", 10, "bold")
)
size_slider.set(5)
size_slider.pack(side="left", padx=3)

make_button(toolbar, "Undo", undo_action).pack(side="left", padx=3)
make_button(toolbar, "Clear", clear_canvas).pack(side="left", padx=3)

palette_bar = tk.Frame(root, bg=PANEL_COLOR, padx=10, pady=4)
palette_bar.pack(pady=(2, 6))

tk.Label(
    palette_bar, text="Quick Colors:", bg=PANEL_COLOR, fg=TEXT_COLOR, font=FONT_MAIN
).pack(side="left", padx=(0, 6))

for label, color_val in QUICK_COLORS:
    fg_text = "white" if color_val in ("black", "blue", "green", "purple") else TEXT_COLOR
    make_button(
        palette_bar,
        label,
        lambda c=color_val: set_color(c),
        bg=color_val,
        fg=fg_text,
        padx=10,
    ).pack(side="left", padx=3)

canvas.bind("<Button-1>", start_drawing)
canvas.bind("<B1-Motion>", draw_motion)
canvas.bind("<ButtonRelease-1>", finish_drawing)

root.mainloop()
