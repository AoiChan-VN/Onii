#### 1. Cấu hình Dự án, Dữ liệu & Bản địa hóa
--- START OF FILE _AOIVerse/project.godot ---
```ini
; Engine configuration file.
; It's best edited using the editor UI and not directly,
; since the parameters that go here are not all obvious.
;
; Format:
;   [section] ; section goes between []
;   param=value ; assign values to parameters

config_version=5

[application]

config/name="AOIVerse"
config/version="0.2.0"
run/main_scene="res://boot/boot.tscn"
config/features=PackedStringArray("4.8", "Mobile")
boot_splash/bg_color=Color(0.0470588, 0.054902, 0.0745098, 1)

[audio]

buses/default_bus_layout="res://content/audio/bus_layout.tres"

[autoload]

AOIApp="*res://boot/aoi_app.gd"

[debug]

gdscript/warnings/shadowed_variable=2
gdscript/warnings/shadowed_global_identifier=2
gdscript/warnings/untyped_declaration=2
gdscript/warnings/inferred_declaration=2
gdscript/warnings/unsafe_property_access=2
gdscript/warnings/unsafe_method_access=2
gdscript/warnings/unsafe_cast=2
gdscript/warnings/unsafe_call_argument=2

[display]

window/size/viewport_width=1920
window/size/viewport_height=1080
window/stretch/mode="canvas_items"
window/stretch/aspect="expand"

[gui]

theme/custom="res://content/ui/theme.tres"

[input]

move_forward={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":87,"key_label":0,"unicode":119,"location":0,"echo":false,"script":null)
, Object(InputEventJoypadMotion,"resource_local_to_scene":false,"resource_name":"","device":-1,"axis":1,"axis_value":-1.0,"script":null)
]
}
move_backward={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":83,"key_label":0,"unicode":115,"location":0,"echo":false,"script":null)
, Object(InputEventJoypadMotion,"resource_local_to_scene":false,"resource_name":"","device":-1,"axis":1,"axis_value":1.0,"script":null)
]
}
move_left={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":65,"key_label":0,"unicode":97,"location":0,"echo":false,"script":null)
, Object(InputEventJoypadMotion,"resource_local_to_scene":false,"resource_name":"","device":-1,"axis":0,"axis_value":-1.0,"script":null)
]
}
move_right={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":68,"key_label":0,"unicode":100,"location":0,"echo":false,"script":null)
, Object(InputEventJoypadMotion,"resource_local_to_scene":false,"resource_name":"","device":-1,"axis":0,"axis_value":1.0,"script":null)
]
}
jump={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":32,"key_label":0,"unicode":32,"location":0,"echo":false,"script":null)
, Object(InputEventJoypadButton,"resource_local_to_scene":false,"resource_name":"","device":-1,"button_index":0,"pressure":0.0,"pressed":true,"script":null)
]
}
sprint={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":4194325,"key_label":0,"unicode":0,"location":0,"echo":false,"script":null)
]
}
dash={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":67,"key_label":0,"unicode":99,"location":0,"echo":false,"script":null)
, Object(InputEventJoypadButton,"resource_local_to_scene":false,"resource_name":"","device":-1,"button_index":1,"pressure":0.0,"pressed":true,"script":null)
]
}
fire={
"deadzone": 0.2,
"events": [Object(InputEventMouseButton,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"button_mask":1,"position":Vector2(0, 0),"global_position":Vector2(0, 0),"factor":1.0,"button_index":1,"canceled":false,"pressed":true,"double_click":false,"script":null)
]
}
aim={
"deadzone": 0.2,
"events": [Object(InputEventMouseButton,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"button_mask":2,"position":Vector2(0, 0),"global_position":Vector2(0, 0),"factor":1.0,"button_index":2,"canceled":false,"pressed":true,"double_click":false,"script":null)
]
}
reload={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":82,"key_label":0,"unicode":114,"location":0,"echo":false,"script":null)
, Object(InputEventJoypadButton,"resource_local_to_scene":false,"resource_name":"","device":-1,"button_index":2,"pressure":0.0,"pressed":true,"script":null)
]
}
flight={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":70,"key_label":0,"unicode":102,"location":0,"echo":false,"script":null)
]
}
skill_1={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":69,"key_label":0,"unicode":101,"location":0,"echo":false,"script":null)
]
}
melee={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":81,"key_label":0,"unicode":113,"location":0,"echo":false,"script":null)
]
}
pause={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":4194305,"key_label":0,"unicode":0,"location":0,"echo":false,"script":null)
, Object(InputEventJoypadButton,"resource_local_to_scene":false,"resource_name":"","device":-1,"button_index":6,"pressure":0.0,"pressed":true,"script":null)
]
}

[input_devices]

pointing/emulate_touch_from_mouse=true

[layer_names]

3d_physics/layer_1="World_Static"
3d_physics/layer_2="Pawn_Player"
3d_physics/layer_3="Pawn_Enemy"
3d_physics/layer_4="Combat_Hitbox"
3d_physics/layer_5="Combat_Hurtbox"
3d_physics/layer_6="Projectile"
3d_physics/layer_7="Interactable"
3d_physics/layer_8="Trigger_Volume"

[physics]

3d/physics_engine="Jolt Physics"
3d/default_gravity=24.0

[rendering]

renderer/rendering_method="mobile"
textures/vram_compression/import_etc2_astc=true
environment/defaults/default_environment="res://content/env/default_env.tres"

[shader_globals]

global_sun_dir={
"type": "vec3",
"value": Vector3(-0.56, -0.34, -0.75)
}
global_sun_color={
"type": "color",
"value": Color(1, 0.78, 0.56, 1)
}
global_fog_color={
"type": "color",
"value": Color(0.86, 0.62, 0.58, 1)
}
global_wind_data={
"type": "vec4",
"value": Vector4(0.8, 0.6, 1, 1.45)
}
global_weather_data={
"type": "vec4",
"value": Vector4(0, 0.12, 0, 0)
}
```

--- START OF FILE _AOIVerse/export_presets.cfg ---
```ini
[preset.0]

name="Android_Prod"
platform="Android"
runnable=true
advanced_options=true
dedicated_server=false
custom_features="production,mobile"
export_filter="all_resources"
include_filter="data/locale/*.json"
exclude_filter="tests/*,tools/*,raw_assets/*,builds/*"
export_path="builds/android/AOIVerse.aab"
encryption_include_filters=""
encryption_exclude_filters=""
encrypt_pck=true
encrypt_directory=true

[preset.0.options]

architectures/armeabi-v7a=false
architectures/arm64-v8a=true
architectures/x86=false
architectures/x86_64=false
gradle_build/use_gradle_build=true
gradle_build/export_format=1
gradle_build/min_sdk="24"
gradle_build/target_sdk="35"
package/unique_name="com.aoiverse.game"
package/name="AOIVerse"
screen/immersive_mode=true
screen/support_small=true
screen/support_normal=true
screen/support_large=true
screen/support_xlarge=true
xr_features/xr_mode=0

[preset.1]

name="Android_Dev"
platform="Android"
runnable=true
advanced_options=false
dedicated_server=false
custom_features="dev,mobile"
export_filter="all_resources"
include_filter="data/locale/*.json"
exclude_filter="raw_assets/*,builds/*"
export_path="builds/android/AOIVerse_dev.apk"
encrypt_pck=false
encrypt_directory=false

[preset.1.options]

architectures/arm64-v8a=true
gradle_build/use_gradle_build=false
gradle_build/export_format=0
package/unique_name="com.aoiverse.game.dev"
package/name="AOIVerse Dev"
screen/immersive_mode=true
```

--- START OF FILE _AOIVerse/content/env/default_env.tres ---
```ini
[gd_resource type="Environment" load_steps=4 format=3 uid="uid://bbimf7o5sxbg4"]

[ext_resource type="Shader" path="res://assets/shaders/sky.gdshader" id="1_sky"]

[sub_resource type="ShaderMaterial" id="ShaderMaterial_sky"]
shader = ExtResource("1_sky")
shader_parameter/day_zenith_color = Color(0.18, 0.34, 0.68, 1)
shader_parameter/night_zenith_color = Color(0.02, 0.04, 0.11, 1)
shader_parameter/storm_sky_color = Color(0.2, 0.24, 0.3, 1)
shader_parameter/cloud_color = Color(0.98, 0.9, 0.88, 1)
shader_parameter/cloud_speed = 0.045
shader_parameter/sun_size = 0.996

[sub_resource type="Sky" id="Sky_1"]
sky_material = SubResource("ShaderMaterial_sky")

[resource]
background_mode = 2
sky = SubResource("Sky_1")
ambient_light_source = 3
ambient_light_sky_contribution = 0.72
tonemap_mode = 3
tonemap_exposure = 1.05
tonemap_white = 1.6
glow_enabled = true
glow_intensity = 0.65
glow_strength = 0.95
glow_bloom = 0.14
glow_hdr_threshold = 1.05
```

--- START OF FILE _AOIVerse/content/ui/theme.tres ---
```ini
[gd_resource type="Theme" load_steps=11 format=3]

[sub_resource type="StyleBoxFlat" id="StyleBoxFlat_btn_disabled"]
bg_color = Color(0.12, 0.14, 0.18, 0.6)
border_width_left = 1
border_width_top = 1
border_width_right = 1
border_width_bottom = 1
border_color = Color(0.32, 0.35, 0.42, 0.4)
corner_radius_top_left = 8
corner_radius_top_right = 8
corner_radius_bottom_right = 8
corner_radius_bottom_left = 8
content_margin_left = 16.0
content_margin_top = 10.0
content_margin_right = 16.0
content_margin_bottom = 10.0

[sub_resource type="StyleBoxFlat" id="StyleBoxFlat_btn_hover"]
bg_color = Color(0.18, 0.26, 0.36, 0.94)
border_width_left = 2
border_width_top = 2
border_width_right = 2
border_width_bottom = 2
border_color = Color(0.94, 0.78, 0.44, 0.95)
corner_radius_top_left = 8
corner_radius_top_right = 8
corner_radius_bottom_right = 8
corner_radius_bottom_left = 8
content_margin_left = 16.0
content_margin_top = 10.0
content_margin_right = 16.0
content_margin_bottom = 10.0

[sub_resource type="StyleBoxFlat" id="StyleBoxFlat_btn_normal"]
bg_color = Color(0.09, 0.13, 0.2, 0.88)
border_width_left = 1
border_width_top = 1
border_width_right = 1
border_width_bottom = 2
border_color = Color(0.76, 0.62, 0.35, 0.75)
corner_radius_top_left = 8
corner_radius_top_right = 8
corner_radius_bottom_right = 8
corner_radius_bottom_left = 8
content_margin_left = 16.0
content_margin_top = 10.0
content_margin_right = 16.0
content_margin_bottom = 10.0

[sub_resource type="StyleBoxFlat" id="StyleBoxFlat_btn_pressed"]
bg_color = Color(0.28, 0.22, 0.14, 0.95)
border_width_left = 2
border_width_top = 2
border_width_right = 2
border_width_bottom = 2
border_color = Color(1, 0.85, 0.5, 1)
corner_radius_top_left = 8
corner_radius_top_right = 8
corner_radius_bottom_right = 8
corner_radius_bottom_left = 8
content_margin_left = 16.0
content_margin_top = 10.0
content_margin_right = 16.0
content_margin_bottom = 10.0

[sub_resource type="StyleBoxFlat" id="StyleBoxFlat_panel"]
bg_color = Color(0.06, 0.08, 0.13, 0.88)
border_width_left = 1
border_width_top = 1
border_width_right = 1
border_width_bottom = 2
border_color = Color(0.76, 0.64, 0.38, 0.65)
corner_radius_top_left = 12
corner_radius_top_right = 12
corner_radius_bottom_right = 12
corner_radius_bottom_left = 12
content_margin_left = 18.0
content_margin_top = 16.0
content_margin_right = 18.0
content_margin_bottom = 16.0

[sub_resource type="StyleBoxFlat" id="StyleBoxFlat_pb_bg"]
bg_color = Color(0.08, 0.1, 0.15, 0.85)
border_width_left = 1
border_width_top = 1
border_width_right = 1
border_width_bottom = 1
border_color = Color(0.35, 0.42, 0.54, 0.6)
corner_radius_top_left = 6
corner_radius_top_right = 6
corner_radius_bottom_right = 6
corner_radius_bottom_left = 6

[sub_resource type="StyleBoxFlat" id="StyleBoxFlat_pb_fill"]
bg_color = Color(0.22, 0.82, 0.68, 0.96)
corner_radius_top_left = 5
corner_radius_top_right = 5
corner_radius_bottom_right = 5
corner_radius_bottom_left = 5

[sub_resource type="StyleBoxFlat" id="StyleBoxFlat_slider_bg"]
bg_color = Color(0.12, 0.15, 0.22, 0.9)
corner_radius_top_left = 4
corner_radius_top_right = 4
corner_radius_bottom_right = 4
corner_radius_bottom_left = 4
content_margin_top = 4.0
content_margin_bottom = 4.0

[sub_resource type="StyleBoxFlat" id="StyleBoxFlat_slider_fill"]
bg_color = Color(0.92, 0.75, 0.4, 0.95)
corner_radius_top_left = 4
corner_radius_top_right = 4
corner_radius_bottom_right = 4
corner_radius_bottom_left = 4

[resource]
default_font_size = 20
Button/colors/font_color = Color(0.95, 0.93, 0.88, 1)
Button/colors/font_disabled_color = Color(0.55, 0.57, 0.62, 0.7)
Button/colors/font_hover_color = Color(1, 0.96, 0.84, 1)
Button/colors/font_pressed_color = Color(1, 0.9, 0.62, 1)
Button/styles/disabled = SubResource("StyleBoxFlat_btn_disabled")
Button/styles/focus = SubResource("StyleBoxFlat_btn_hover")
Button/styles/hover = SubResource("StyleBoxFlat_btn_hover")
Button/styles/normal = SubResource("StyleBoxFlat_btn_normal")
Button/styles/pressed = SubResource("StyleBoxFlat_btn_pressed")
HSlider/styles/grabber_area = SubResource("StyleBoxFlat_slider_fill")
HSlider/styles/grabber_area_highlight = SubResource("StyleBoxFlat_slider_fill")
HSlider/styles/slider = SubResource("StyleBoxFlat_slider_bg")
Label/colors/font_color = Color(0.94, 0.93, 0.9, 1)
Label/colors/font_shadow_color = Color(0, 0, 0, 0.55)
Label/constants/shadow_offset_x = 1
Label/constants/shadow_offset_y = 1
PanelContainer/styles/panel = SubResource("StyleBoxFlat_panel")
ProgressBar/styles/background = SubResource("StyleBoxFlat_pb_bg")
ProgressBar/styles/fill = SubResource("StyleBoxFlat_pb_fill")
```

--- START OF FILE _AOIVerse/data/locale/strings.json ---
```json
{
  "en": {
    "GAME_TITLE": "AOIVerse",
    "GAME_SUBTITLE": "Celestial Sword Sanctum · AOIEngine",
    "BTN_ENTER_SANCTUM": "ENTER SANCTUM",
    "BTN_SETTINGS": "SETTINGS",
    "BTN_RESUME": "RESUME",
    "BTN_RESTART": "RESTART TRIAL",
    "BTN_EXIT_LOBBY": "RETURN TO LOBBY",
    "BTN_START_TRIAL": "START WAVE TRIAL",
    "BTN_CONFIRM": "CONFIRM",
    "BTN_CANCEL": "CANCEL",
    "BTN_CLOSE": "CLOSE",
    "LBL_LOADOUT": "CULTIVATOR LOADOUT",
    "LBL_CHARACTER": "Cultivator",
    "LBL_WEAPON": "Spirit Armament",
    "LBL_PROFILE_STATS": "REALM RECORD",
    "LBL_BEST_WAVE": "Best Wave",
    "LBL_BEST_SCORE": "High Score",
    "LBL_TOTAL_KILLS": "Constructs Slain",
    "LBL_SETTINGS_TITLE": "SYSTEM CONFIGURATION",
    "LBL_GRAPHICS_TIER": "Quality Preset",
    "LBL_ATMOS_PRESET": "Sky & Weather",
    "LBL_MASTER_VOL": "Master Volume",
    "LBL_BGM_VOL": "Music Volume",
    "LBL_SFX_VOL": "SFX Volume",
    "LBL_LOOK_SENS": "Look Sensitivity",
    "LBL_INVERT_Y": "Invert Y Axis",
    "LBL_AIM_ASSIST": "Aim Assist",
    "LBL_LANGUAGE": "Language",
    "LBL_PAUSED": "SANCTUM PAUSED",
    "LBL_TRIAL_COMPLETE": "TRIAL CONCLUDED",
    "LBL_DEFEATED": "SPIRIT SHATTERED",
    "HUD_JUMP": "JUMP",
    "HUD_DASH": "DASH",
    "HUD_FIRE": "FIRE",
    "HUD_AIM": "AIM",
    "HUD_RELOAD": "RELOAD",
    "HUD_FLIGHT": "SWORD FLIGHT",
    "HUD_SKILL": "VOLLEY",
    "HUD_MELEE": "SLASH",
    "HUD_WAVE": "WAVE",
    "HUD_SCORE": "SCORE",
    "HUD_RELOADING": "RECHARGING...",
    "HUD_FLIGHT_ON": "SWORD FLIGHT ACTIVE",
    "PHASE_WAIT": "SANCTUM IDLE",
    "PHASE_WARMUP": "GATHERING QI...",
    "PHASE_ACTIVE": "TRIAL ACTIVE",
    "PHASE_POST": "TRIAL ENDED",
    "CHAR_QINGYUN": "Qingyun Swordmaster",
    "CHAR_XUANMING": "Xuanming Phantom",
    "WPN_SPIRIT_REPEATER": "Spirit Repeater",
    "WPN_JADE_BURST": "Jade Skybreaker",
    "ITEM_SPIRIT_JADE": "Spirit Jade",
    "MSG_WAVE_START": "Wave %d Incoming!",
    "MSG_WAVE_CLEAR": "Wave %d Cleared! (+%d Gold)",
    "MSG_EXIT_CONFIRM": "Return to the Celestial Lobby? Current trial progress will be saved."
  },
  "vi": {
    "GAME_TITLE": "AOIVerse",
    "GAME_SUBTITLE": "Thiên Kiếm Bí Cảnh · AOIEngine",
    "BTN_ENTER_SANCTUM": "TIẾN VÀO BÍ CẢNH",
    "BTN_SETTINGS": "CÀI ĐẶT",
    "BTN_RESUME": "TIẾP TỤC",
    "BTN_RESTART": "THỬ THÁCH LẠI",
    "BTN_EXIT_LOBBY": "VỀ SẢNH CHÍNH",
    "BTN_START_TRIAL": "KHAI MỞ THỬ THÁCH",
    "BTN_CONFIRM": "XÁC NHẬN",
    "BTN_CANCEL": "HỦY BỎ",
    "BTN_CLOSE": "ĐÓNG",
    "LBL_LOADOUT": "TRANG BỊ TU SĨ",
    "LBL_CHARACTER": "Tu Sĩ",
    "LBL_WEAPON": "Linh Khí",
    "LBL_PROFILE_STATS": "CHIẾN TÍCH ĐẠO LỘ",
    "LBL_BEST_WAVE": "Ải Cao Nhất",
    "LBL_BEST_SCORE": "Điểm Cao Nhất",
    "LBL_TOTAL_KILLS": "Khôi Lỗi Đã Diệt",
    "LBL_SETTINGS_TITLE": "THIẾT LẬP HỆ THỐNG",
    "LBL_GRAPHICS_TIER": "Chất Lượng Đồ Họa",
    "LBL_ATMOS_PRESET": "Thiên Thời & Khí Hậu",
    "LBL_MASTER_VOL": "Âm Lượng Tổng",
    "LBL_BGM_VOL": "Nhạc Nền",
    "LBL_SFX_VOL": "Hiệu Ứng Âm Thanh",
    "LBL_LOOK_SENS": "Độ Nhạy Xoay Góc Nhìn",
    "LBL_INVERT_Y": "Đảo Ngược Trục Dọc",
    "LBL_AIM_ASSIST": "Hỗ Trợ Ngắm",
    "LBL_LANGUAGE": "Ngôn Ngữ",
    "LBL_PAUSED": "TẠM DỪNG",
    "LBL_TRIAL_COMPLETE": "HOÀN THÀNH THỬ THÁCH",
    "LBL_DEFEATED": "NGUYÊN THẦN TAN RÃ",
    "HUD_JUMP": "NHẢY",
    "HUD_DASH": "LƯỚT",
    "HUD_FIRE": "BẮN",
    "HUD_AIM": "NGẮM",
    "HUD_RELOAD": "NẠP",
    "HUD_FLIGHT": "NGỰ KIẾM",
    "HUD_SKILL": "VẠN KIẾM",
    "HUD_MELEE": "CHÉM",
    "HUD_WAVE": "ĐỢT",
    "HUD_SCORE": "ĐIỂM",
    "HUD_RELOADING": "ĐANG TỤ LINH...",
    "HUD_FLIGHT_ON": "NGỰ KIẾM PHI HÀNH",
    "PHASE_WAIT": "TĨNH TU",
    "PHASE_WARMUP": "TỤ KHÍ...",
    "PHASE_ACTIVE": "ĐANG CHIẾN ĐẤU",
    "PHASE_POST": "KẾT THÚC",
    "CHAR_QINGYUN": "Thanh Vân Kiếm Tu",
    "CHAR_XUANMING": "Huyền Minh Ảnh Sát",
    "WPN_SPIRIT_REPEATER": "Linh Văn Liên Nỏ",
    "WPN_JADE_BURST": "Ngọc Tiêu Phá Quân",
    "ITEM_SPIRIT_JADE": "Linh Ngọc",
    "MSG_WAVE_START": "Đợt Khôi Lỗi Thứ %d Xuất Hiện!",
    "MSG_WAVE_CLEAR": "Vượt Ải %d! (+%d Vàng)",
    "MSG_EXIT_CONFIRM": "Quay về Sảnh Chính? Chiến tích hiện tại sẽ được lưu lại."
  },
  "ja": {
    "GAME_TITLE": "AOIVerse",
    "GAME_SUBTITLE": "天剣聖域 · AOIEngine",
    "BTN_ENTER_SANCTUM": "聖域へ入る",
    "BTN_SETTINGS": "設定",
    "BTN_RESUME": "再開",
    "BTN_RESTART": "再挑戦",
    "BTN_EXIT_LOBBY": "ロビーへ戻る",
    "BTN_START_TRIAL": "試練開始",
    "BTN_CONFIRM": "確認",
    "BTN_CANCEL": "キャンセル",
    "BTN_CLOSE": "閉じる",
    "LBL_LOADOUT": "修行者装備",
    "LBL_CHARACTER": "修行者",
    "LBL_WEAPON": "霊器",
    "LBL_PROFILE_STATS": "戦績記録",
    "LBL_BEST_WAVE": "最高ウェーブ",
    "LBL_BEST_SCORE": "ハイスコア",
    "LBL_TOTAL_KILLS": "撃破数",
    "LBL_SETTINGS_TITLE": "システム設定",
    "LBL_GRAPHICS_TIER": "画質プリセット",
    "LBL_ATMOS_PRESET": "空と天候",
    "LBL_MASTER_VOL": "マスター音量",
    "LBL_BGM_VOL": "BGM音量",
    "LBL_SFX_VOL": "効果音音量",
    "LBL_LOOK_SENS": "カメラ感度",
    "LBL_INVERT_Y": "Y軸反転",
    "LBL_AIM_ASSIST": "エイムアシスト",
    "LBL_LANGUAGE": "言語",
    "LBL_PAUSED": "一時停止",
    "LBL_TRIAL_COMPLETE": "試練達成",
    "LBL_DEFEATED": "霊力枯渇",
    "HUD_JUMP": "跳躍",
    "HUD_DASH": "瞬歩",
    "HUD_FIRE": "射撃",
    "HUD_AIM": "照準",
    "HUD_RELOAD": "装填",
    "HUD_FLIGHT": "御剣飛行",
    "HUD_SKILL": "万剣",
    "HUD_MELEE": "斬撃",
    "HUD_WAVE": "WAVE",
    "HUD_SCORE": "SCORE",
    "HUD_RELOADING": "霊力充填中...",
    "HUD_FLIGHT_ON": "御剣飛行中",
    "PHASE_WAIT": "待機",
    "PHASE_WARMUP": "霊気収束...",
    "PHASE_ACTIVE": "戦闘中",
    "PHASE_POST": "終了",
    "CHAR_QINGYUN": "青雲剣修",
    "CHAR_XUANMING": "玄冥影殺",
    "WPN_SPIRIT_REPEATER": "霊紋連弩",
    "WPN_JADE_BURST": "玉霄破軍",
    "ITEM_SPIRIT_JADE": "霊玉",
    "MSG_WAVE_START": "ウェーブ %d 出現！",
    "MSG_WAVE_CLEAR": "ウェーブ %d クリア！(+%d Gold)",
    "MSG_EXIT_CONFIRM": "ロビーに戻りますか？現在の記録は保存されます。"
  },
  "ko": {
    "GAME_TITLE": "AOIVerse",
    "GAME_SUBTITLE": "천검 성역 · AOIEngine",
    "BTN_ENTER_SANCTUM": "성역 입장",
    "BTN_SETTINGS": "설정",
    "BTN_RESUME": "계속하기",
    "BTN_RESTART": "다시 도전",
    "BTN_EXIT_LOBBY": "로비로 돌아가기",
    "BTN_START_TRIAL": "시련 시작",
    "BTN_CONFIRM": "확인",
    "BTN_CANCEL": "취소",
    "BTN_CLOSE": "닫기",
    "LBL_LOADOUT": "수행자 장비",
    "LBL_CHARACTER": "수행자",
    "LBL_WEAPON": "영기",
    "LBL_PROFILE_STATS": "수행 기록",
    "LBL_BEST_WAVE": "최고 웨이브",
    "LBL_BEST_SCORE": "최고 점수",
    "LBL_TOTAL_KILLS": "처치 수",
    "LBL_SETTINGS_TITLE": "시스템 설정",
    "LBL_GRAPHICS_TIER": "그래픽 품질",
    "LBL_ATMOS_PRESET": "하늘 및 날씨",
    "LBL_MASTER_VOL": "전체 음량",
    "LBL_BGM_VOL": "배경음악",
    "LBL_SFX_VOL": "효과음",
    "LBL_LOOK_SENS": "시점 감도",
    "LBL_INVERT_Y": "Y축 반전",
    "LBL_AIM_ASSIST": "조준 보정",
    "LBL_LANGUAGE": "언어",
    "LBL_PAUSED": "일시 정지",
    "LBL_TRIAL_COMPLETE": "시련 완료",
    "LBL_DEFEATED": "영혼 붕괴",
    "HUD_JUMP": "점프",
    "HUD_DASH": "대시",
    "HUD_FIRE": "발사",
    "HUD_AIM": "조준",
    "HUD_RELOAD": "재장전",
    "HUD_FLIGHT": "어검비행",
    "HUD_SKILL": "만검귀종",
    "HUD_MELEE": "베기",
    "HUD_WAVE": "웨이브",
    "HUD_SCORE": "점수",
    "HUD_RELOADING": "재충전 중...",
    "HUD_FLIGHT_ON": "어검비행 활성",
    "PHASE_WAIT": "대기",
    "PHASE_WARMUP": "영기 응축...",
    "PHASE_ACTIVE": "전투 중",
    "PHASE_POST": "종료",
    "CHAR_QINGYUN": "청운 검수",
    "CHAR_XUANMING": "현명 영살",
    "WPN_SPIRIT_REPEATER": "영문 연노",
    "WPN_JADE_BURST": "옥소 파군",
    "ITEM_SPIRIT_JADE": "영옥",
    "MSG_WAVE_START": "웨이브 %d 시작!",
    "MSG_WAVE_CLEAR": "웨이브 %d 클리어! (+%d Gold)",
    "MSG_EXIT_CONFIRM": "로비로 돌아가시겠습니까? 현재 기록은 저장됩니다."
  },
  "zh_CN": {
    "GAME_TITLE": "AOIVerse",
    "GAME_SUBTITLE": "天剑圣境 · AOIEngine",
    "BTN_ENTER_SANCTUM": "进入秘境",
    "BTN_SETTINGS": "系统设置",
    "BTN_RESUME": "继续修行",
    "BTN_RESTART": "重新试炼",
    "BTN_EXIT_LOBBY": "返回大殿",
    "BTN_START_TRIAL": "开启试炼",
    "BTN_CONFIRM": "确认",
    "BTN_CANCEL": "取消",
    "BTN_CLOSE": "关闭",
    "LBL_LOADOUT": "修士配置",
    "LBL_CHARACTER": "角色",
    "LBL_WEAPON": "灵器",
    "LBL_PROFILE_STATS": "道途战绩",
    "LBL_BEST_WAVE": "最高波次",
    "LBL_BEST_SCORE": "最高积分",
    "LBL_TOTAL_KILLS": "斩妖除魔",
    "LBL_SETTINGS_TITLE": "系统设置",
    "LBL_GRAPHICS_TIER": "画质等级",
    "LBL_ATMOS_PRESET": "天时气象",
    "LBL_MASTER_VOL": "主音量",
    "LBL_BGM_VOL": "背景音乐",
    "LBL_SFX_VOL": "音效音量",
    "LBL_LOOK_SENS": "视角灵敏度",
    "LBL_INVERT_Y": "反转Y轴",
    "LBL_AIM_ASSIST": "辅助瞄准",
    "LBL_LANGUAGE": "语言",
    "LBL_PAUSED": "秘境暂停",
    "LBL_TRIAL_COMPLETE": "试炼圆满",
    "LBL_DEFEATED": "元神重创",
    "HUD_JUMP": "跳跃",
    "HUD_DASH": "瞬步",
    "HUD_FIRE": "灵击",
    "HUD_AIM": "凝神",
    "HUD_RELOAD": "聚灵",
    "HUD_FLIGHT": "御剑",
    "HUD_SKILL": "万剑",
    "HUD_MELEE": "斩击",
    "HUD_WAVE": "波次",
    "HUD_SCORE": "积分",
    "HUD_RELOADING": "聚灵中...",
    "HUD_FLIGHT_ON": "御剑飞行中",
    "PHASE_WAIT": "静修",
    "PHASE_WARMUP": "聚气中...",
    "PHASE_ACTIVE": "试炼激战",
    "PHASE_POST": "试炼结束",
    "CHAR_QINGYUN": "青云剑修",
    "CHAR_XUANMING": "玄冥影煞",
    "WPN_SPIRIT_REPEATER": "灵纹连弩",
    "WPN_JADE_BURST": "玉霄破军",
    "ITEM_SPIRIT_JADE": "灵玉",
    "MSG_WAVE_START": "第 %d 波傀儡来袭！",
    "MSG_WAVE_CLEAR": "通关第 %d 波！(+%d 金币)",
    "MSG_EXIT_CONFIRM": "返回大殿？当前战绩将自动保存。"
  }
}
```

--- START OF FILE _AOIVerse/data/schemas/char_data.gd ---
```gdscript
class_name CharData
extends Resource
## Playable character config for AOIVerse.

@export var id: StringName = &""
@export var name_key: String = ""
@export var rarity: ItemData.Rarity = ItemData.Rarity.EPIC
@export var base_hp: float = 1000.0
@export var base_stam: float = 100.0
@export var base_atk: float = 120.0
@export var base_def: float = 80.0
@export var move_speed: float = 7.0
@export var sprint_speed: float = 10.2
@export var flight_speed: float = 16.5
@export var dash_cost: float = 22.0
@export var default_weapon_id: StringName = &"wpn_spirit_repeater"
@export var primary_color: Color = Color(0.28, 0.24, 0.54, 1.0)
@export var accent_color: Color = Color(0.38, 0.88, 1.0, 1.0)
@export var scene: PackedScene = null
@export var icon: Texture2D = null
```

--- START OF FILE _AOIVerse/data/schemas/weapon_data.gd ---
```gdscript
class_name WeaponData
extends Resource
## Weapon ballistics config for AOIVerse.

enum FireMode {
	SEMI,
	AUTO,
	BURST,
	MELEE,
}

@export var id: StringName = &""
@export var name_key: String = ""
@export var mode: FireMode = FireMode.AUTO
@export var dmg: float = 34.0
@export var head_mult: float = 2.0
@export var crit_rate: float = 0.2
@export var crit_mult: float = 1.65
@export var rpm: float = 650.0
@export var mag_size: int = 30
@export var reload_sec: float = 1.6
@export var recoil_v: float = 1.2
@export var recoil_h: float = 0.45
@export var spread_deg: float = 0.7
@export var burst_count: int = 3
@export var proj_speed: float = 115.0
@export var range_m: float = 140.0
@export var proj_color: Color = Color(0.42, 0.92, 1.0, 1.0)
@export var scene: PackedScene = null
```

--- START OF FILE _AOIVerse/data/schemas/game_cfg.gd ---
```gdscript
class_name GameCfg
extends Resource
## Global AOIVerse simulation and tuning config.

@export var gravity: float = 24.0
@export var max_party: int = 4
@export var crit_mult: float = 1.5
@export var net_tick_hz: int = 30
@export var aim_assist: bool = true
@export var aim_assist_power: float = 0.35
@export var coyote_sec: float = 0.14
@export var jump_buffer_sec: float = 0.14
@export var dash_cooldown_sec: float = 0.75
@export var skill_cooldown_sec: float = 4.5
```

--- START OF FILE _AOIVerse/data/data_registry.gd ---
```gdscript
class_name DataRegistry
extends RefCounted
## Typed runtime registry for CharData, WeaponData, and ItemData tables.

const CHAR_PATHS: PackedStringArray = [
	"res://data/tables/chars/char_qingyun.tres",
	"res://data/tables/chars/char_xuanming.tres",
]
const WEAPON_PATHS: PackedStringArray = [
	"res://data/tables/weapons/wpn_spirit_repeater.tres",
	"res://data/tables/weapons/wpn_jade_burst.tres",
]
const ITEM_PATHS: PackedStringArray = [
	"res://data/tables/items/item_spirit_jade.tres",
]

var chars: Dictionary[StringName, CharData] = {}
var weapons: Dictionary[StringName, WeaponData] = {}
var items: Dictionary[StringName, ItemData] = {}
var char_order: Array[CharData] = []
var weapon_order: Array[WeaponData] = []


func load_all() -> void:
	chars.clear()
	weapons.clear()
	items.clear()
	char_order.clear()
	weapon_order.clear()

	for p: String in CHAR_PATHS:
		if ResourceLoader.exists(p):
			var c: CharData = ResourceLoader.load(p) as CharData
			if c != null and not c.id.is_empty():
				chars[c.id] = c
				char_order.append(c)

	for p: String in WEAPON_PATHS:
		if ResourceLoader.exists(p):
			var w: WeaponData = ResourceLoader.load(p) as WeaponData
			if w != null and not w.id.is_empty():
				weapons[w.id] = w
				weapon_order.append(w)

	for p: String in ITEM_PATHS:
		if ResourceLoader.exists(p):
			var it: ItemData = ResourceLoader.load(p) as ItemData
			if it != null and not it.id.is_empty():
				items[it.id] = it


func get_char(id: StringName) -> CharData:
	if chars.has(id):
		return chars[id]
	return char_order[0] if not char_order.is_empty() else null


func get_weapon(id: StringName) -> WeaponData:
	if weapons.has(id):
		return weapons[id]
	return weapon_order[0] if not weapon_order.is_empty() else null
```

--- START OF FILE _AOIVerse/data/tables/game_cfg.tres ---
```ini
[gd_resource type="Resource" script_class="GameCfg" load_steps=2 format=3]

[ext_resource type="Script" path="res://data/schemas/game_cfg.gd" id="1_cfg"]

[resource]
script = ExtResource("1_cfg")
gravity = 24.0
max_party = 4
crit_mult = 1.5
net_tick_hz = 30
aim_assist = true
aim_assist_power = 0.35
coyote_sec = 0.14
jump_buffer_sec = 0.14
dash_cooldown_sec = 0.75
skill_cooldown_sec = 4.5
```

--- START OF FILE _AOIVerse/data/tables/chars/char_qingyun.tres ---
```ini
[gd_resource type="Resource" script_class="CharData" load_steps=2 format=3]

[ext_resource type="Script" path="res://data/schemas/char_data.gd" id="1_char"]

[resource]
script = ExtResource("1_char")
id = &"char_qingyun"
name_key = "CHAR_QINGYUN"
rarity = 3
base_hp = 1000.0
base_stam = 100.0
base_atk = 120.0
base_def = 85.0
move_speed = 7.0
sprint_speed = 10.2
flight_speed = 17.0
dash_cost = 20.0
default_weapon_id = &"wpn_spirit_repeater"
primary_color = Color(0.32, 0.28, 0.62, 1)
accent_color = Color(0.45, 0.92, 1, 1)
```

--- START OF FILE _AOIVerse/data/tables/chars/char_xuanming.tres ---
```ini
[gd_resource type="Resource" script_class="CharData" load_steps=2 format=3]

[ext_resource type="Script" path="res://data/schemas/char_data.gd" id="1_char"]

[resource]
script = ExtResource("1_char")
id = &"char_xuanming"
name_key = "CHAR_XUANMING"
rarity = 4
base_hp = 880.0
base_stam = 125.0
base_atk = 148.0
base_def = 65.0
move_speed = 7.8
sprint_speed = 11.4
flight_speed = 19.5
dash_cost = 16.0
default_weapon_id = &"wpn_jade_burst"
primary_color = Color(0.18, 0.14, 0.32, 1)
accent_color = Color(0.84, 0.54, 1, 1)
```

--- START OF FILE _AOIVerse/data/tables/weapons/wpn_spirit_repeater.tres ---
```ini
[gd_resource type="Resource" script_class="WeaponData" load_steps=2 format=3]

[ext_resource type="Script" path="res://data/schemas/weapon_data.gd" id="1_wpn"]

[resource]
script = ExtResource("1_wpn")
id = &"wpn_spirit_repeater"
name_key = "WPN_SPIRIT_REPEATER"
mode = 1
dmg = 42.0
head_mult = 2.0
crit_rate = 0.22
crit_mult = 1.65
rpm = 620.0
mag_size = 32
reload_sec = 1.45
recoil_v = 1.05
recoil_h = 0.42
spread_deg = 0.65
burst_count = 1
proj_speed = 125.0
range_m = 145.0
proj_color = Color(0.38, 0.94, 1, 1)
```

--- START OF FILE _AOIVerse/data/tables/weapons/wpn_jade_burst.tres ---
```ini
[gd_resource type="Resource" script_class="WeaponData" load_steps=2 format=3]

[ext_resource type="Script" path="res://data/schemas/weapon_data.gd" id="1_wpn"]

[resource]
script = ExtResource("1_wpn")
id = &"wpn_jade_burst"
name_key = "WPN_JADE_BURST"
mode = 2
dmg = 68.0
head_mult = 2.25
crit_rate = 0.32
crit_mult = 1.85
rpm = 240.0
mag_size = 18
reload_sec = 1.75
recoil_v = 1.85
recoil_h = 0.55
spread_deg = 0.35
burst_count = 3
proj_speed = 145.0
range_m = 175.0
proj_color = Color(1, 0.82, 0.38, 1)
```

--- START OF FILE _AOIVerse/data/tables/items/item_spirit_jade.tres ---
```ini
[gd_resource type="Resource" script_class="ItemData" load_steps=2 format=3]

[ext_resource type="Script" path="res://data/schemas/item_data.gd" id="1_item"]

[resource]
script = ExtResource("1_item")
id = &"item_spirit_jade"
name_key = "ITEM_SPIRIT_JADE"
desc_key = "ITEM_SPIRIT_JADE"
rarity = 4
max_stack = 999
tradeable = false
```

---

#### 2. AOIEngine Core & Boot & UI Layer
--- START OF FILE _AOIVerse/aoi/core/log.gd ---
```gdscript
class_name AOILog
extends AOIService
## Structured logger, persistent session log writer, and performance telemetry.

signal logged(line: String)

enum Level {
	DEBUG,
	INFO,
	WARN,
	ERROR,
}

class PerfSnap extends RefCounted:
	var fps: int = 0
	var mem_mb: float = 0.0
	var draw_calls: int = 0
	var audio_ms: float = 0.0

const MAX_LINES: int = 256
const LOG_DIR: String = "user://logs/"
const LOG_PATH: String = "user://logs/aoiverse_latest.log"

var min_level: Level = Level.DEBUG
var warn_count: int = 0
var error_count: int = 0
var _lines: Array[String] = []
var _file: FileAccess = null


func _on_init() -> void:
	if OS.has_feature("production"):
		min_level = Level.WARN
	if not DirAccess.dir_exists_absolute(LOG_DIR):
		var _mk_err: Error = DirAccess.make_dir_recursive_absolute(LOG_DIR)
	_file = FileAccess.open(LOG_PATH, FileAccess.WRITE)


func _on_stop() -> void:
	flush_file()
	if _file != null:
		_file.close()
		_file = null


func debug(tag: String, msg: String) -> void:
	_write(Level.DEBUG, tag, msg)


func info(tag: String, msg: String) -> void:
	_write(Level.INFO, tag, msg)


func warn(tag: String, msg: String) -> void:
	warn_count += 1
	_write(Level.WARN, tag, msg)


func error(tag: String, msg: String) -> void:
	error_count += 1
	_write(Level.ERROR, tag, msg)


func flush_file() -> void:
	if _file != null:
		_file.flush()


func snap() -> PerfSnap:
	var s: PerfSnap = PerfSnap.new()
	s.fps = int(Engine.get_frames_per_second())
	s.mem_mb = Performance.get_monitor(Performance.MEMORY_STATIC) / 1048576.0
	s.draw_calls = int(Performance.get_monitor(Performance.RENDER_TOTAL_DRAW_CALLS_IN_FRAME))
	s.audio_ms = AudioServer.get_output_latency() * 1000.0
	return s


func history() -> Array[String]:
	return _lines.duplicate()


func _write(lvl: Level, tag: String, msg: String) -> void:
	if lvl < min_level:
		return
	var line: String = "[%s][%s][%s] %s" % [
		Time.get_time_string_from_system(),
		Level.keys()[int(lvl)],
		tag,
		msg,
	]
	_lines.append(line)
	if _lines.size() > MAX_LINES:
		_lines.remove_at(0)
	if _file != null:
		_file.store_line(line)
	logged.emit(line)

	match lvl:
		Level.WARN:
			push_warning(line)
		Level.ERROR:
			push_error(line)
		_:
			print(line)
```

--- START OF FILE _AOIVerse/aoi/core/config.gd ---
```gdscript
class_name AOIConfig
extends AOIService
## Settings persistence (.cfg), GameCfg loader, and Viewport/RenderingServer scaling.

signal tier_changed(new_tier: Tier)
signal setting_changed(sec: String, key: String, val: Variant)

enum Tier {
	LOW,
	MEDIUM,
	HIGH,
	ULTRA,
}

const CFG_PATH: String = "user://settings.cfg"
const GAME_CFG_PATH: String = "res://data/tables/game_cfg.tres"

var tier: Tier = Tier.HIGH
var game_cfg: GameCfg = null
var _cfg: ConfigFile = ConfigFile.new()
var _log: AOILog = null


func bind(log_svc: AOILog) -> void:
	_log = log_svc


func _on_init() -> void:
	DisplayServer.screen_set_keep_on(true)
	RenderingServer.set_default_clear_color(Color(0.04, 0.05, 0.07, 1.0))
	_load_game_cfg()

	var err: Error = _cfg.load(CFG_PATH)
	if err != OK:
		_write_defaults()
	var saved_tier: int = get_int("graphics", "tier", int(_auto_tier()))
	apply_tier(clampi(saved_tier, Tier.LOW, Tier.ULTRA) as Tier)


func get_val(sec: String, key: String, fallback: Variant = null) -> Variant:
	return _cfg.get_value(sec, key, fallback)


func get_int(sec: String, key: String, fallback: int = 0) -> int:
	var raw: Variant = _cfg.get_value(sec, key, fallback)
	var s: String = str(raw)
	return s.to_int() if s.is_valid_int() else fallback


func get_float(sec: String, key: String, fallback: float = 0.0) -> float:
	var raw: Variant = _cfg.get_value(sec, key, fallback)
	var s: String = str(raw)
	return s.to_float() if s.is_valid_float() else fallback


func get_bool(sec: String, key: String, fallback: bool = false) -> bool:
	var raw: Variant = _cfg.get_value(sec, key, fallback)
	if raw is bool:
		return str(raw) == "true"
	return str(raw).to_lower() == "true" or str(raw) == "1"


func get_str(sec: String, key: String, fallback: String = "") -> String:
	var raw: Variant = _cfg.get_value(sec, key, fallback)
	return fallback if raw == null else str(raw)


func set_val(sec: String, key: String, val: Variant, save_now: bool = true) -> void:
	_cfg.set_value(sec, key, val)
	setting_changed.emit(sec, key, val)
	if save_now:
		flush()


func flush() -> void:
	var err: Error = _cfg.save(CFG_PATH)
	if err != OK and _log != null:
		_log.error("AOIConfig", "Save failed (%d)" % err)


func apply_tier(next_tier: Tier) -> void:
	tier = next_tier
	var app: Node = get_app()
	var vp: Viewport = app.get_viewport() if app != null else null
	var scale_3d: float = 1.0
	var msaa_mode: Viewport.MSAA = Viewport.MSAA_DISABLED

	match next_tier:
		Tier.LOW:
			Engine.max_fps = 30
			scale_3d = 0.65
			msaa_mode = Viewport.MSAA_DISABLED
		Tier.MEDIUM:
			Engine.max_fps = 60
			scale_3d = 0.80
			msaa_mode = Viewport.MSAA_DISABLED
		Tier.HIGH:
			Engine.max_fps = 60
			scale_3d = 1.0
			msaa_mode = Viewport.MSAA_2X
		Tier.ULTRA:
			Engine.max_fps = 120
			scale_3d = 1.0
			msaa_mode = Viewport.MSAA_4X

	if vp != null:
		vp.scaling_3d_scale = scale_3d
		vp.msaa_3d = msaa_mode

	set_val("graphics", "tier", int(next_tier), true)
	tier_changed.emit(next_tier)


func _load_game_cfg() -> void:
	if ResourceLoader.exists(GAME_CFG_PATH):
		var res: Resource = ResourceLoader.load(GAME_CFG_PATH)
		if res is GameCfg:
			game_cfg = res as GameCfg
			return
	game_cfg = GameCfg.new()
	if _log != null:
		_log.warn("AOIConfig", "Using default GameCfg")


func _auto_tier() -> Tier:
	return Tier.MEDIUM if OS.get_processor_count() <= 4 else Tier.HIGH


func _write_defaults() -> void:
	_cfg.set_value("audio", "master", 1.0)
	_cfg.set_value("audio", "bgm", 0.75)
	_cfg.set_value("audio", "sfx", 1.0)
	_cfg.set_value("audio", "voice", 1.0)
	_cfg.set_value("audio", "ui", 0.9)
	_cfg.set_value("controls", "sens", 1.0)
	_cfg.set_value("controls", "invert_y", false)
	_cfg.set_value("controls", "aim_assist", true)
	_cfg.set_value("locale", "lang", "en")
	_cfg.set_value("graphics", "tier", int(_auto_tier()))
	_cfg.set_value("graphics", "atmos", 0)
	flush()
```

--- START OF FILE _AOIVerse/aoi/core/save.gd ---
```gdscript
class_name AOISave
extends AOIService
## Crash-safe atomic encrypted profile persistence with backup rotation and checksum.

signal profile_updated

const SAVE_PATH_FMT: String = "user://aoiverse_slot_%d.dat"
const BAK_PATH_FMT: String = "user://aoiverse_slot_%d.bak"
const TMP_PATH_FMT: String = "user://aoiverse_slot_%d.tmp"
const SCHEMA_VER: int = 2
const LOCAL_KEY: String = "AOIVERSE_LOCAL_SAVE_KEY_V2"

var _log: AOILog = null
var _data: Dictionary[String, Variant] = {}
var _dirty: bool = false
var _active_slot: int = 0


func bind(log_svc: AOILog) -> void:
	_log = log_svc


func _on_init() -> void:
	var _loaded: Dictionary[String, Variant] = load_slot(0)


func load_slot(slot: int = 0) -> Dictionary[String, Variant]:
	_active_slot = slot
	var primary: String = SAVE_PATH_FMT % slot
	var backup: String = BAK_PATH_FMT % slot

	var parsed: Dictionary[String, Variant] = _try_read_encrypted(primary)
	if parsed.is_empty() and FileAccess.file_exists(backup):
		if _log != null:
			_log.warn("AOISave", "Primary corrupt/missing, restoring backup slot %d" % slot)
		parsed = _try_read_encrypted(backup)

	if parsed.is_empty():
		_data = _default_profile()
		var _saved: bool = save_slot(slot)
		return _data

	_data = _migrate(parsed)
	return _data


func save_slot(slot: int = 0) -> bool:
	_active_slot = slot
	var primary: String = SAVE_PATH_FMT % slot
	var backup: String = BAK_PATH_FMT % slot
	var tmp_path: String = TMP_PATH_FMT % slot

	_data["updated_at"] = Time.get_unix_time_from_system()
	var payload_json: String = JSON.stringify(_data)
	var envelope: Dictionary[String, String] = {
		"sha256": payload_json.sha256_text(),
		"payload": payload_json,
	}

	var file: FileAccess = FileAccess.open_encrypted_with_pass(tmp_path, FileAccess.WRITE, LOCAL_KEY)
	if file == null:
		if _log != null:
			_log.error("AOISave", "Write temp failed slot %d" % slot)
		return false

	var ok: bool = file.store_string(JSON.stringify(envelope))
	file.close()
	if not ok:
		return false

	if FileAccess.file_exists(primary):
		var _cp_err: Error = DirAccess.copy_absolute(primary, backup)
	var mv_err: Error = DirAccess.rename_absolute(tmp_path, primary)
	if mv_err != OK:
		if _log != null:
			_log.error("AOISave", "Atomic rename failed (%d)" % mv_err)
		return false

	_dirty = false
	profile_updated.emit()
	return true


func flush_dirty() -> void:
	if _dirty:
		var _saved: bool = save_slot(_active_slot)


func data() -> Dictionary[String, Variant]:
	return _data


func mark_dirty() -> void:
	_dirty = true


func get_char_id() -> StringName:
	return StringName(str(_data.get("char_id", "char_qingyun")))


func set_char_id(cid: StringName) -> void:
	_data["char_id"] = String(cid)
	mark_dirty()
	profile_updated.emit()


func get_weapon_id() -> StringName:
	return StringName(str(_data.get("weapon_id", "wpn_spirit_repeater")))


func set_weapon_id(wid: StringName) -> void:
	_data["weapon_id"] = String(wid)
	mark_dirty()
	profile_updated.emit()


func get_currency(cid: String) -> int:
	var raw: Variant = _data.get("currencies", null)
	if raw is Dictionary:
		var cur_map: Dictionary = raw
		var s: String = str(cur_map.get(cid, 0))
		return s.to_int() if s.is_valid_int() else 0
	return 0


func add_currency(cid: String, delta_val: int) -> int:
	var raw: Variant = _data.get("currencies", null)
	var cur_map: Dictionary = raw if raw is Dictionary else {}
	var prev_s: String = str(cur_map.get(cid, 0))
	var prev: int = prev_s.to_int() if prev_s.is_valid_int() else 0
	var next_val: int = maxi(0, prev + delta_val)
	cur_map[cid] = next_val
	_data["currencies"] = cur_map
	mark_dirty()
	profile_updated.emit()
	return next_val


func get_stat_int(key: String, fallback: int = 0) -> int:
	var s: String = str(_data.get(key, fallback))
	return s.to_int() if s.is_valid_int() else fallback


func record_match_result(score: int, kills: int, wave: int, gold_reward: int) -> void:
	var prev_score: int = get_stat_int("best_score", 0)
	var prev_wave: int = get_stat_int("best_wave", 0)
	var prev_kills: int = get_stat_int("total_kills", 0)
	_data["best_score"] = maxi(prev_score, score)
	_data["best_wave"] = maxi(prev_wave, wave)
	_data["total_kills"] = prev_kills + maxi(0, kills)
	var _g: int = add_currency("gold", maxi(0, gold_reward))
	var _saved: bool = save_slot(_active_slot)


func _try_read_encrypted(path: String) -> Dictionary[String, Variant]:
	var empty: Dictionary[String, Variant] = {}
	if not FileAccess.file_exists(path):
		return empty
	var file: FileAccess = FileAccess.open_encrypted_with_pass(path, FileAccess.READ, LOCAL_KEY)
	if file == null:
		return empty
	var raw_txt: String = file.get_as_text()
	file.close()

	var json: JSON = JSON.new()
	if json.parse(raw_txt) != OK or not (json.data is Dictionary):
		return empty

	var outer: Dictionary = json.data
	var payload_str: String = ""
	if outer.has("sha256") and outer.has("payload"):
		payload_str = str(outer.get("payload", ""))
		var expected_hash: String = str(outer.get("sha256", ""))
		if payload_str.sha256_text() != expected_hash:
			if _log != null:
				_log.error("AOISave", "Checksum mismatch on %s" % path)
			return empty
		var inner_json: JSON = JSON.new()
		if inner_json.parse(payload_str) != OK or not (inner_json.data is Dictionary):
			return empty
		outer = inner_json.data

	var typed: Dictionary[String, Variant] = {}
	for k: Variant in outer.keys():
		typed[str(k)] = outer[k]
	return typed


func _default_profile() -> Dictionary[String, Variant]:
	var now: float = Time.get_unix_time_from_system()
	var profile: Dictionary[String, Variant] = {}
	var currencies: Dictionary[String, int] = {}
	currencies["gold"] = 500
	currencies["gem"] = 20
	profile["schema_ver"] = SCHEMA_VER
	profile["currencies"] = currencies
	profile["char_id"] = "char_qingyun"
	profile["weapon_id"] = "wpn_spirit_repeater"
	profile["best_score"] = 0
	profile["best_wave"] = 0
	profile["total_kills"] = 0
	profile["created_at"] = now
	profile["updated_at"] = now
	return profile


func _migrate(d: Dictionary[String, Variant]) -> Dictionary[String, Variant]:
	var ver_s: String = str(d.get("schema_ver", 0))
	var v: int = ver_s.to_int() if ver_s.is_valid_int() else 0
	if v < 2:
		if str(d.get("char_id", "")) == "char_01" or not d.has("char_id"):
			d["char_id"] = "char_qingyun"
		if not d.has("weapon_id"):
			d["weapon_id"] = "wpn_spirit_repeater"
		if not d.has("best_score"):
			d["best_score"] = 0
		if not d.has("best_wave"):
			d["best_wave"] = 0
		if not d.has("total_kills"):
			d["total_kills"] = 0
		d["schema_ver"] = 2
	return d
```

--- START OF FILE _AOIVerse/aoi/core/locale.gd ---
```gdscript
class_name AOILocale
extends AOIService
## Runtime locale switcher loading strings.json directly into TranslationServer.

signal locale_changed(code: String)

const LOCALES: PackedStringArray = ["en", "vi", "ja", "ko", "zh_CN"]
const STRINGS_PATH: String = "res://data/locale/strings.json"

var current: String = "en"
var _cfg: AOIConfig = null
var _loaded: bool = false


func bind(cfg_svc: AOIConfig) -> void:
	_cfg = cfg_svc


func _on_init() -> void:
	load_tables()
	var saved: String = "en"
	if _cfg != null:
		saved = _cfg.get_str("locale", "lang", "en")
	set_locale(saved)


func load_tables() -> void:
	if _loaded or not FileAccess.file_exists(STRINGS_PATH):
		return
	var raw_txt: String = FileAccess.get_file_as_string(STRINGS_PATH)
	var json: JSON = JSON.new()
	if json.parse(raw_txt) != OK or not (json.data is Dictionary):
		return

	var root_dict: Dictionary = json.data
	for code_var: Variant in root_dict.keys():
		var code: String = str(code_var)
		var table_var: Variant = root_dict[code_var]
		if not (table_var is Dictionary):
			continue
		var table: Dictionary = table_var
		var tr_obj: Translation = Translation.new()
		tr_obj.locale = code
		for k_var: Variant in table.keys():
			tr_obj.add_message(StringName(str(k_var)), str(table[k_var]))
		TranslationServer.add_translation(tr_obj)
	_loaded = true


func set_locale(code: String) -> void:
	var target: String = code if LOCALES.has(code) else "en"
	current = target
	TranslationServer.set_locale(target)
	if _cfg != null:
		_cfg.set_val("locale", "lang", target)
	locale_changed.emit(target)
```

--- START OF FILE _AOIVerse/aoi/core/assets.gd ---
```gdscript
class_name AOIAssets
extends AOIService
## Live-Ops .pck patch mounting, manifest verification, and async SHA-256 worker.

signal patch_progress(progress: float, status: String)
signal patch_done(ok: bool)

const PATCH_DIR: String = "user://patches/"

var _log: AOILog = null
var _jobs: AOIJobs = null
var _packs: Dictionary[String, bool] = {}
var _preloaded: Dictionary[String, Resource] = {}


func bind(log_svc: AOILog, job_svc: AOIJobs) -> void:
	_log = log_svc
	_jobs = job_svc


func _on_init() -> void:
	if not DirAccess.dir_exists_absolute(PATCH_DIR):
		var err: Error = DirAccess.make_dir_recursive_absolute(PATCH_DIR)
		if err != OK and _log != null:
			_log.error("AOIAssets", "Create patch dir failed (%d)" % err)


func mount_local_packs() -> void:
	var dir: DirAccess = DirAccess.open(PATCH_DIR)
	if dir == null:
		return
	var err: Error = dir.list_dir_begin()
	if err != OK:
		return

	var pcks: PackedStringArray = PackedStringArray()
	var entry: String = dir.get_next()
	while entry != "":
		if not dir.current_is_dir() and entry.ends_with(".pck"):
			pcks.append(entry)
		entry = dir.get_next()
	dir.list_dir_end()

	pcks.sort()
	for pck_name: String in pcks:
		var _ok: bool = mount_pck(PATCH_DIR + pck_name)


func verify_sha256_async(path: String, expected: String, on_done: Callable) -> void:
	if _jobs == null:
		var hash_str: String = FileAccess.get_sha256(path)
		if on_done.is_valid():
			on_done.call(hash_str == expected, hash_str)
		return

	var box: Array[String] = [""]
	var work: Callable = func() -> void:
		box[0] = FileAccess.get_sha256(path)
	var done: Callable = func() -> void:
		if on_done.is_valid():
			on_done.call(box[0] == expected, box[0])
	var _id: int = _jobs.run(work, done, false, "AOISha256")


func mount_pck(pck_path: String, replace: bool = true) -> bool:
	if _packs.has(pck_path):
		return true
	var ok: bool = ProjectSettings.load_resource_pack(pck_path, replace)
	if ok:
		_packs[pck_path] = true
		if _log != null:
			_log.info("AOIAssets", "Mounted: %s" % pck_path)
	elif _log != null:
		_log.error("AOIAssets", "Mount failed: %s" % pck_path)
	return ok


func preload_resources(paths: PackedStringArray) -> void:
	var total: int = maxi(1, paths.size())
	var idx: int = 0
	for p: String in paths:
		idx += 1
		if ResourceLoader.exists(p) and not _preloaded.has(p):
			var res: Resource = ResourceLoader.load(p)
			if res != null:
				_preloaded[p] = res
		patch_progress.emit(float(idx) / float(total), "Caching %d/%d" % [idx, total])


func check_manifest(url: String) -> void:
	patch_progress.emit(0.0, "Checking assets...")
	if url.is_empty():
		patch_progress.emit(1.0, "Offline Ready")
		patch_done.emit(true)
		return

	if AOIApp.net != null:
		AOIApp.net.request_json(
			"/manifest.json",
			HTTPClient.METHOD_GET,
			{},
			func(ok: bool, _code: int, body: Variant) -> void:
				if ok and body is Dictionary and _log != null:
					var m: Dictionary = body
					_log.info("AOIAssets", "Manifest ver: %s" % str(m.get("version", "0")))
				patch_progress.emit(1.0, "Ready")
				patch_done.emit(true)
		)
	else:
		patch_progress.emit(1.0, "Ready")
		patch_done.emit(true)
```

--- START OF FILE _AOIVerse/aoi/core/audio.gd ---
```gdscript
class_name AOIAudio
extends AOIService
## AudioServer bus routing, BGM crossfade, 2D/3D SFX pools, and procedural synth fallbacks.

const SFX_POOL_SIZE: int = 16
const SFX_3D_POOL_SIZE: int = 12
const UI_POOL_SIZE: int = 4
const MIX_RATE: int = 22050

var _cfg: AOIConfig = null
var _bgm_a: AudioStreamPlayer = null
var _bgm_b: AudioStreamPlayer = null
var _use_a: bool = true
var _sfx: Array[AudioStreamPlayer] = []
var _sfx_3d: Array[AudioStreamPlayer3D] = []
var _ui_players: Array[AudioStreamPlayer] = []
var _cursor: int = 0
var _cursor_3d: int = 0
var _cursor_ui: int = 0
var _synth: Dictionary[StringName, AudioStreamWAV] = {}


func bind(cfg_svc: AOIConfig) -> void:
	_cfg = cfg_svc


func _on_init() -> void:
	var app: Node = get_app()
	if app == null:
		return

	var root: Node = Node.new()
	root.name = "AOIAudioRoot"
	app.add_child(root)

	_bgm_a = AudioStreamPlayer.new()
	_bgm_a.bus = &"BGM"
	root.add_child(_bgm_a)

	_bgm_b = AudioStreamPlayer.new()
	_bgm_b.bus = &"BGM"
	root.add_child(_bgm_b)

	for i: int in SFX_POOL_SIZE:
		var p: AudioStreamPlayer = AudioStreamPlayer.new()
		p.bus = &"SFX"
		root.add_child(p)
		_sfx.append(p)

	for i: int in SFX_3D_POOL_SIZE:
		var p3: AudioStreamPlayer3D = AudioStreamPlayer3D.new()
		p3.bus = &"SFX"
		p3.max_distance = 65.0
		p3.attenuation_model = AudioStreamPlayer3D.ATTENUATION_INVERSE_DISTANCE
		root.add_child(p3)
		_sfx_3d.append(p3)

	for i: int in UI_POOL_SIZE:
		var pu: AudioStreamPlayer = AudioStreamPlayer.new()
		pu.bus = &"UI"
		root.add_child(pu)
		_ui_players.append(pu)

	_build_synth_bank()
	_sync_volumes()


func play_bgm(stream: AudioStream, fade_sec: float = 0.6) -> void:
	if stream == null or _bgm_a == null or _bgm_b == null:
		return
	var in_p: AudioStreamPlayer = _bgm_b if _use_a else _bgm_a
	var out_p: AudioStreamPlayer = _bgm_a if _use_a else _bgm_b
	_use_a = not _use_a

	in_p.stream = stream
	in_p.volume_db = -80.0
	in_p.play()

	var tw: Tween = in_p.create_tween()
	var _p1: PropertyTweener = tw.set_parallel(true).tween_property(in_p, "volume_db", 0.0, fade_sec)
	if out_p.playing:
		var _p2: PropertyTweener = tw.tween_property(out_p, "volume_db", -80.0, fade_sec)
		var _cb: CallbackTweener = tw.chain().tween_callback(out_p.stop)


func play_sfx(stream: AudioStream, bus: StringName = &"SFX", jitter: float = 0.0, vol_db: float = 0.0) -> void:
	if stream == null or _sfx.is_empty():
		return
	var p: AudioStreamPlayer = _sfx[_cursor]
	_cursor = (_cursor + 1) % _sfx.size()
	p.bus = bus
	p.stream = stream
	p.volume_db = vol_db
	p.pitch_scale = 1.0 + randf_range(-jitter, jitter)
	p.play()


func play_sfx_id(cue_id: StringName, jitter: float = 0.06, vol_db: float = -4.0) -> void:
	if _synth.has(cue_id):
		play_sfx(_synth[cue_id], &"SFX", jitter, vol_db)


func play_sfx_3d(stream: AudioStream, world_pos: Vector3, jitter: float = 0.06, vol_db: float = -2.0) -> void:
	if stream == null or _sfx_3d.is_empty():
		return
	var p: AudioStreamPlayer3D = _sfx_3d[_cursor_3d]
	_cursor_3d = (_cursor_3d + 1) % _sfx_3d.size()
	p.global_position = world_pos
	p.stream = stream
	p.volume_db = vol_db
	p.pitch_scale = 1.0 + randf_range(-jitter, jitter)
	p.play()


func play_sfx_3d_id(cue_id: StringName, world_pos: Vector3, jitter: float = 0.08, vol_db: float = -3.0) -> void:
	if _synth.has(cue_id):
		play_sfx_3d(_synth[cue_id], world_pos, jitter, vol_db)


func play_ui(cue_id: StringName = &"ui_click") -> void:
	if _ui_players.is_empty() or not _synth.has(cue_id):
		return
	var pu: AudioStreamPlayer = _ui_players[_cursor_ui]
	_cursor_ui = (_cursor_ui + 1) % _ui_players.size()
	pu.stream = _synth[cue_id]
	pu.volume_db = -6.0
	pu.pitch_scale = randf_range(0.97, 1.03)
	pu.play()


func set_bus_vol(bus: StringName, linear_val: float, persist_key: String = "") -> void:
	var idx: int = AudioServer.get_bus_index(bus)
	if idx != -1:
		var clamped: float = clampf(linear_val, 0.0001, 1.0)
		AudioServer.set_bus_volume_db(idx, linear_to_db(clamped))
		AudioServer.set_bus_mute(idx, linear_val <= 0.001)
	if not persist_key.is_empty() and _cfg != null:
		_cfg.set_val("audio", persist_key, clampf(linear_val, 0.0, 1.0), true)


func _sync_volumes() -> void:
	if _cfg == null:
		return
	set_bus_vol(&"Master", _cfg.get_float("audio", "master", 1.0))
	set_bus_vol(&"BGM", _cfg.get_float("audio", "bgm", 0.75))
	set_bus_vol(&"SFX", _cfg.get_float("audio", "sfx", 1.0))
	set_bus_vol(&"Voice", _cfg.get_float("audio", "voice", 1.0))
	set_bus_vol(&"UI", _cfg.get_float("audio", "ui", 0.9))


func _build_synth_bank() -> void:
	_synth[&"ui_click"] = _gen_tone(780.0, 520.0, 0.055, 0.28, false)
	_synth[&"shot"] = _gen_tone(920.0, 210.0, 0.095, 0.35, true)
	_synth[&"sword_slash"] = _gen_tone(640.0, 180.0, 0.14, 0.34, true)
	_synth[&"hit_body"] = _gen_tone(320.0, 110.0, 0.075, 0.36, true)
	_synth[&"hit_crit"] = _gen_tone(1240.0, 880.0, 0.14, 0.40, false)
	_synth[&"dash"] = _gen_tone(460.0, 160.0, 0.15, 0.30, true)
	_synth[&"jump"] = _gen_tone(240.0, 460.0, 0.11, 0.26, false)
	_synth[&"reload"] = _gen_tone(540.0, 810.0, 0.12, 0.25, false)
	_synth[&"skill"] = _gen_tone(880.0, 1420.0, 0.24, 0.36, false)
	_synth[&"defeat"] = _gen_tone(420.0, 95.0, 0.28, 0.42, true)


func _gen_tone(f0: float, f1: float, dur_sec: float, amp: float, add_noise: bool) -> AudioStreamWAV:
	var n: int = maxi(64, int(float(MIX_RATE) * dur_sec))
	var buf: PackedByteArray = PackedByteArray()
	buf.resize(n * 2)
	var phase: float = 0.0
	for i: int in n:
		var t: float = float(i) / float(n)
		var freq: float = lerpf(f0, f1, t)
		phase += TAU * freq / float(MIX_RATE)
		var env: float = (1.0 - t) * (1.0 - t)
		var sig: float = sin(phase)
		if add_noise:
			sig = sig * 0.55 + randf_range(-1.0, 1.0) * 0.45
		var sample_i: int = clampi(int(sig * env * amp * 32767.0), -32767, 32767)
		buf.encode_s16(i * 2, sample_i)

	var wav: AudioStreamWAV = AudioStreamWAV.new()
	wav.format = AudioStreamWAV.FORMAT_16_BITS
	wav.mix_rate = MIX_RATE
	wav.stereo = false
	wav.data = buf
	return wav
```

--- START OF FILE _AOIVerse/aoi/core/net.gd ---
```gdscript
class_name AOINet
extends AOIService
## REST transport layer with retry backoff and latency tracking.

const TIMEOUT_SEC: float = 8.0

var base_url: String = ""
var token: String = ""
var ping_ms: int = 0
var _log: AOILog = null
var _active: Array[HTTPRequest] = []


func bind(log_svc: AOILog) -> void:
	_log = log_svc


func _on_stop() -> void:
	for req: HTTPRequest in _active:
		if is_instance_valid(req):
			req.cancel_request()
			req.queue_free()
	_active.clear()


func request_json(
	endpoint: String,
	method: HTTPClient.Method,
	payload: Dictionary[String, Variant] = {},
	on_done: Callable = Callable(),
	retries: int = 1
) -> void:
	var app: Node = get_app()
	if app == null or base_url.is_empty():
		if on_done.is_valid():
			on_done.call(false, 0, {})
		return

	var started_ms: int = Time.get_ticks_msec()
	var http: HTTPRequest = HTTPRequest.new()
	http.timeout = TIMEOUT_SEC
	app.add_child(http)
	_active.append(http)

	var headers: PackedStringArray = PackedStringArray([
		"Content-Type: application/json",
		"X-App-Version: %s" % str(ProjectSettings.get_setting("application/config/version", "0.2.0")),
	])
	if not token.is_empty():
		headers.append("Authorization: Bearer %s" % token)

	var conn_err: int = http.request_completed.connect(
		func(res: int, code: int, _hdrs: PackedStringArray, body: PackedByteArray) -> void:
			_active.erase(http)
			http.queue_free()
			var ok: bool = res == HTTPRequest.RESULT_SUCCESS and code >= 200 and code < 300
			if ok:
				ping_ms = maxi(1, Time.get_ticks_msec() - started_ms)
			elif retries > 0 and (res != HTTPRequest.RESULT_SUCCESS or code >= 500):
				request_json(endpoint, method, payload, on_done, retries - 1)
				return

			var parsed: Variant = {}
			if body.size() > 0:
				parsed = JSON.parse_string(body.get_string_from_utf8())
			if on_done.is_valid():
				on_done.call(ok, code, parsed)
	)
	if conn_err != OK and _log != null:
		_log.error("AOINet", "HTTP bind failed (%d)" % conn_err)

	var body_str: String = "" if payload.is_empty() else JSON.stringify(payload)
	var req_err: Error = http.request(base_url + endpoint, headers, method, body_str)
	if req_err != OK:
		_active.erase(http)
		http.queue_free()
		if _log != null:
			_log.error("AOINet", "HTTP request error %d" % req_err)
		if on_done.is_valid():
			on_done.call(false, 0, {})
```

--- START OF FILE _AOIVerse/aoi/core/scene.gd ---
```gdscript
class_name AOIScene
extends AOIService
## Threaded async scene switcher with flicker-free overlay fade-out and recovery.

signal load_started(path: String)
signal load_progress(pct: float)
signal load_done(path: String)
signal load_failed(path: String)

const OVERLAY_PATH: String = "res://content/ui/loading_ui.tscn"

var _log: AOILog = null
var _ui: AOIUI = null
var _loading: bool = false
var _target: String = ""
var _overlay: Control = null
var _buf: Array = []
var _swap_frames: int = -1


func bind(log_svc: AOILog, ui_svc: AOIUI) -> void:
	_log = log_svc
	_ui = ui_svc


func is_loading() -> bool:
	return _loading


func go_to(path: String) -> void:
	if _loading:
		if _log != null:
			_log.warn("AOIScene", "Already loading: %s" % _target)
		return
	if not ResourceLoader.exists(path):
		if _log != null:
			_log.error("AOIScene", "Missing scene: %s" % path)
		load_failed.emit(path)
		return

	_loading = true
	_target = path
	_swap_frames = -1
	_show_overlay()
	load_started.emit(path)

	var err: Error = ResourceLoader.load_threaded_request(path)
	if err != OK:
		if _log != null:
			_log.error("AOIScene", "Threaded load error %d for %s" % [err, path])
		_finish(false)


func _on_tick(_delta: float) -> void:
	if _swap_frames > 0:
		_swap_frames -= 1
		return
	if _swap_frames == 0:
		_swap_frames = -1
		_finish(true)
		return
	if not _loading:
		return

	var st: ResourceLoader.ThreadLoadStatus = ResourceLoader.load_threaded_get_status(_target, _buf)
	var pct: float = 0.0
	if not _buf.is_empty():
		var s_pct: String = str(_buf[0])
		if s_pct.is_valid_float():
			pct = s_pct.to_float()
	load_progress.emit(pct)

	match st:
		ResourceLoader.THREAD_LOAD_LOADED:
			load_progress.emit(1.0)
			var packed: PackedScene = ResourceLoader.load_threaded_get(_target) as PackedScene
			_swap_scene(packed)
		ResourceLoader.THREAD_LOAD_FAILED, ResourceLoader.THREAD_LOAD_INVALID_RESOURCE:
			if _log != null:
				_log.error("AOIScene", "Failed load: %s" % _target)
			_finish(false)


func _swap_scene(packed: PackedScene) -> void:
	var app: Node = get_app()
	if packed == null or app == null:
		_finish(false)
		return
	if _ui != null:
		_ui.clear_scene_ui()

	var err: Error = app.get_tree().change_scene_to_packed(packed)
	if err != OK:
		if _log != null:
			_log.error("AOIScene", "Scene swap error %d" % err)
		_finish(false)
		return

	_swap_frames = 2


func _finish(ok: bool) -> void:
	var done_path: String = _target
	_loading = false
	_target = ""

	if is_instance_valid(_overlay):
		var ov_ref: Control = _overlay
		_overlay = null
		var tw: Tween = ov_ref.create_tween()
		var _p: PropertyTweener = tw.tween_property(ov_ref, "modulate:a", 0.0, 0.22)
		var _cb: CallbackTweener = tw.tween_callback(ov_ref.queue_free)

	if ok:
		load_done.emit(done_path)
	else:
		load_failed.emit(done_path)


func _show_overlay() -> void:
	if is_instance_valid(_overlay):
		_overlay.queue_free()
		_overlay = null
	if _ui == null or not ResourceLoader.exists(OVERLAY_PATH):
		return
	var packed: PackedScene = ResourceLoader.load(OVERLAY_PATH) as PackedScene
	if packed == null:
		return
	var node: Node = packed.instantiate()
	if node is Control:
		_overlay = node as Control
		_overlay.modulate.a = 1.0
		_ui.mount_overlay(_overlay)
	else:
		node.queue_free()
```

--- START OF FILE _AOIVerse/aoi/ui/ui_view.gd ---
```gdscript
class_name UIView
extends Control
## Base panel/screen contract managed by AOIUI with optional animated transitions.

signal close_requested(view: UIView)

@export var allow_back_close: bool = true
@export var animate_open: bool = true


func on_open(_params: Dictionary[StringName, Variant] = {}) -> void:
	pass


func on_close() -> void:
	pass


func on_pause() -> void:
	visible = false


func on_resume() -> void:
	visible = true


func play_enter_anim() -> void:
	if not animate_open:
		return
	modulate.a = 0.0
	var tw: Tween = create_tween()
	var _p: PropertyTweener = tw.tween_property(self, "modulate:a", 1.0, 0.16)


func close() -> void:
	close_requested.emit(self)
```

--- START OF FILE _AOIVerse/aoi/ui/ui_mgr.gd ---
```gdscript
class_name AOIUI
extends AOIService
## Layered UI stack manager with modal dialogs and toast banners.

enum Layer {
	BASE = 10,
	HUD = 20,
	WINDOW = 30,
	POPUP = 40,
	OVERLAY = 100,
}

const CONFIRM_PATH: String = "res://content/ui/confirm_ui.tscn"

var _log: AOILog = null
var _layers: Dictionary[int, CanvasLayer] = {}
var _stack: Array[UIView] = []
var _toast_box: VBoxContainer = null


func bind(log_svc: AOILog) -> void:
	_log = log_svc


func _on_init() -> void:
	var app: Node = get_app()
	if app == null:
		return
	var root: Node = Node.new()
	root.name = "AOIUIRoot"
	app.add_child(root)

	for lv: int in Layer.values():
		var canvas: CanvasLayer = CanvasLayer.new()
		canvas.layer = lv
		canvas.name = "Layer_%d" % lv
		root.add_child(canvas)
		_layers[lv] = canvas

	_build_toast_container()


func open_view(scene: PackedScene, layer: Layer = Layer.WINDOW, params: Dictionary[StringName, Variant] = {}) -> UIView:
	if scene == null:
		return null
	var node: Node = scene.instantiate()
	if not (node is UIView):
		if _log != null:
			_log.error("AOIUI", "Root must extend UIView: %s" % scene.resource_path)
		node.queue_free()
		return null

	var view: UIView = node as UIView
	var target_layer: CanvasLayer = _layers.get(int(layer), null)
	if target_layer == null:
		view.queue_free()
		return null

	if layer >= Layer.WINDOW and layer < Layer.OVERLAY and not _stack.is_empty():
		var top_prev: UIView = _stack[_stack.size() - 1]
		top_prev.on_pause()

	target_layer.add_child(view)
	var err: int = view.close_requested.connect(close_view)
	if err != OK and _log != null:
		_log.warn("AOIUI", "Bind close failed (%d)" % err)

	if layer >= Layer.WINDOW and layer < Layer.OVERLAY:
		_stack.append(view)

	view.on_open(params)
	view.play_enter_anim()
	return view


func close_view(view: UIView) -> void:
	if not is_instance_valid(view):
		return
	var was_modal: bool = _stack.has(view)
	_stack.erase(view)
	view.on_close()
	view.queue_free()
	if was_modal and not _stack.is_empty():
		var top_next: UIView = _stack[_stack.size() - 1]
		if is_instance_valid(top_next):
			top_next.on_resume()


func pop_window() -> bool:
	if _stack.is_empty():
		return false
	var top: UIView = _stack[_stack.size() - 1]
	if top.allow_back_close:
		close_view(top)
		return true
	return false


func has_modal() -> bool:
	return not _stack.is_empty()


func clear_scene_ui() -> void:
	clear_layer(Layer.BASE)
	clear_layer(Layer.HUD)
	clear_layer(Layer.WINDOW)
	clear_layer(Layer.POPUP)


func clear_layer(layer: Layer) -> void:
	var canvas: CanvasLayer = _layers.get(int(layer), null)
	if canvas == null:
		return
	for child: Node in canvas.get_children():
		if child is UIView:
			var view: UIView = child as UIView
			_stack.erase(view)
			view.on_close()
		child.queue_free()


func mount_overlay(control: Control) -> void:
	if control == null:
		return
	var ov: CanvasLayer = _layers.get(int(Layer.OVERLAY), null)
	if ov != null:
		ov.add_child(control)


func toast(msg: String, accent: Color = Color(0.95, 0.85, 0.48, 1.0), hold_sec: float = 2.4) -> void:
	if not is_instance_valid(_toast_box):
		return
	var panel: PanelContainer = PanelContainer.new()
	panel.mouse_filter = Control.MOUSE_FILTER_IGNORE
	var lbl: Label = Label.new()
	lbl.text = msg
	lbl.horizontal_alignment = HORIZONTAL_ALIGNMENT_CENTER
	lbl.add_theme_color_override("font_color", accent)
	lbl.add_theme_font_size_override("font_size", 22)
	panel.add_child(lbl)
	panel.modulate.a = 0.0
	_toast_box.add_child(panel)

	var tw: Tween = panel.create_tween()
	var _p1: PropertyTweener = tw.tween_property(panel, "modulate:a", 1.0, 0.16)
	var _p2: IntervalTweener = tw.tween_interval(hold_sec)
	var _p3: PropertyTweener = tw.tween_property(panel, "modulate:a", 0.0, 0.28)
	var _cb: CallbackTweener = tw.tween_callback(panel.queue_free)


func confirm(title_txt: String, body_txt: String, on_ok: Callable) -> void:
	if not ResourceLoader.exists(CONFIRM_PATH):
		if on_ok.is_valid():
			on_ok.call()
		return
	var packed: PackedScene = ResourceLoader.load(CONFIRM_PATH) as PackedScene
	if packed == null:
		return
	var params: Dictionary[StringName, Variant] = {
		&"title": title_txt,
		&"body": body_txt,
		&"on_ok": on_ok,
	}
	var _v: UIView = open_view(packed, Layer.POPUP, params)


func _build_toast_container() -> void:
	var ov: CanvasLayer = _layers.get(int(Layer.OVERLAY), null)
	if ov == null:
		return
	var margin: MarginContainer = MarginContainer.new()
	margin.name = "ToastAnchor"
	margin.set_anchors_preset(Control.PRESET_TOP_WIDE)
	margin.mouse_filter = Control.MOUSE_FILTER_IGNORE
	margin.add_theme_constant_override("margin_top", 84)
	ov.add_child(margin)

	var center: CenterContainer = CenterContainer.new()
	center.mouse_filter = Control.MOUSE_FILTER_IGNORE
	margin.add_child(center)

	_toast_box = VBoxContainer.new()
	_toast_box.mouse_filter = Control.MOUSE_FILTER_IGNORE
	_toast_box.add_theme_constant_override("separation", 8)
	center.add_child(_toast_box)
```

--- START OF FILE _AOIVerse/aoi/ui/joypad.gd ---
```gdscript
class_name Joypad
extends Control
## Multi-touch virtual thumbstick using _input() touch-index locking so drags never bleed into camera look.

signal moved(dir: Vector2)

@export var max_radius: float = 84.0
@export var deadzone: float = 0.15
@export var ring_color: Color = Color(1.0, 1.0, 1.0, 0.24)
@export var knob_color: Color = Color(0.95, 0.85, 0.56, 0.72)

var dir: Vector2 = Vector2.ZERO
var _touch_idx: int = -1
var _center: Vector2 = Vector2.ZERO
var _knob: Vector2 = Vector2.ZERO


func _ready() -> void:
	_center = size * 0.5
	var err: int = resized.connect(_on_resized)
	if err != OK:
		push_warning("[Joypad] Connect resized failed (%d)" % err)


func _notification(what: int) -> void:
	if what == NOTIFICATION_VISIBILITY_CHANGED and not is_visible_in_tree():
		_reset()


func _on_resized() -> void:
	_center = size * 0.5
	queue_redraw()


func _input(event: InputEvent) -> void:
	if not is_visible_in_tree():
		return

	if event is InputEventScreenTouch:
		var touch: InputEventScreenTouch = event as InputEventScreenTouch
		if touch.pressed and _touch_idx == -1:
			if get_global_rect().has_point(touch.position):
				_touch_idx = touch.index
				_update_from_global(touch.position)
				get_viewport().set_input_as_handled()
		elif not touch.pressed and touch.index == _touch_idx:
			_reset()
			get_viewport().set_input_as_handled()
	elif event is InputEventScreenDrag:
		var drag: InputEventScreenDrag = event as InputEventScreenDrag
		if drag.index == _touch_idx:
			_update_from_global(drag.position)
			get_viewport().set_input_as_handled()


func _draw() -> void:
	draw_arc(_center, max_radius, 0.0, TAU, 36, ring_color, 3.0, true)
	draw_circle(_center + _knob, max_radius * 0.38, knob_color)


func _update_from_global(global_pos: Vector2) -> void:
	var local_pos: Vector2 = get_global_transform_with_canvas().affine_inverse() * global_pos
	var delta_v: Vector2 = (local_pos - _center).limit_length(max_radius)
	_knob = delta_v

	var ratio: float = delta_v.length() / maxf(1.0, max_radius)
	if ratio <= deadzone:
		dir = Vector2.ZERO
	else:
		var strength: float = (ratio - deadzone) / maxf(0.001, 1.0 - deadzone)
		dir = delta_v.normalized() * strength

	moved.emit(dir)
	queue_redraw()


func _reset() -> void:
	_touch_idx = -1
	_knob = Vector2.ZERO
	dir = Vector2.ZERO
	moved.emit(Vector2.ZERO)
	queue_redraw()
```

--- START OF FILE _AOIVerse/boot/aoi_app.gd ---
```gdscript
extends Node
## AOIEngine single Autoload root managing AOIRegistry, AOIFlow, and DataRegistry.

var registry: AOIRegistry = AOIRegistry.new()
var flow: AOIFlow = AOIFlow.new()
var data: DataRegistry = DataRegistry.new()

var logger: AOILog = null
var jobs: AOIJobs = null
var config: AOIConfig = null
var save: AOISave = null
var locale: AOILocale = null
var assets: AOIAssets = null
var audio: AOIAudio = null
var net: AOINet = null
var ui: AOIUI = null
var scene: AOIScene = null


func _ready() -> void:
	process_mode = Node.PROCESS_MODE_ALWAYS
	_boot()
	var ver: String = str(Engine.get_version_info().get("string", "4.8"))
	logger.info("AOIEngine", "Booted AOIVerse (Godot %s | Jolt)" % ver)


func _process(delta: float) -> void:
	registry.tick_all(delta)


func _unhandled_input(event: InputEvent) -> void:
	if event.is_action_pressed("ui_cancel") and ui != null:
		if ui.pop_window():
			get_viewport().set_input_as_handled()


func _notification(what: int) -> void:
	match what:
		NOTIFICATION_APPLICATION_PAUSED, NOTIFICATION_APPLICATION_FOCUS_OUT:
			if save != null:
				save.flush_dirty()
			if logger != null:
				logger.flush_file()
		NOTIFICATION_WM_CLOSE_REQUEST:
			if save != null:
				save.flush_dirty()
			registry.stop_all()


func _boot() -> void:
	logger = AOILog.new()
	var _s0: AOIService = registry.add(AOILog, logger, self)

	jobs = AOIJobs.new()
	jobs.bind(logger)
	var _s1: AOIService = registry.add(AOIJobs, jobs, self)

	config = AOIConfig.new()
	config.bind(logger)
	var _s2: AOIService = registry.add(AOIConfig, config, self)

	save = AOISave.new()
	save.bind(logger)
	var _s3: AOIService = registry.add(AOISave, save, self)

	locale = AOILocale.new()
	locale.bind(config)
	var _s4: AOIService = registry.add(AOILocale, locale, self)

	assets = AOIAssets.new()
	assets.bind(logger, jobs)
	var _s5: AOIService = registry.add(AOIAssets, assets, self)

	audio = AOIAudio.new()
	audio.bind(config)
	var _s6: AOIService = registry.add(AOIAudio, audio, self)

	net = AOINet.new()
	net.bind(logger)
	var _s7: AOIService = registry.add(AOINet, net, self)

	ui = AOIUI.new()
	ui.bind(logger)
	var _s8: AOIService = registry.add(AOIUI, ui, self)

	scene = AOIScene.new()
	scene.bind(logger, ui)
	var _s9: AOIService = registry.add(AOIScene, scene, self)

	data.load_all()
```

--- START OF FILE _AOIVerse/boot/boot.gd ---
```gdscript
extends Control
## AOIVerse bootloader controller.

const LOBBY_PATH: String = "res://content/worlds/lobby.tscn"
const PRELOAD_LIST: PackedStringArray = [
	"res://content/ui/lobby_ui.tscn",
	"res://content/ui/match_ui.tscn",
	"res://content/prefabs/player_pawn.tscn",
]

@onready var _status: Label = %StatusLabel
@onready var _ver: Label = %VersionLabel


func _ready() -> void:
	var ver: String = str(ProjectSettings.get_setting("application/config/version", "0.2.0"))
	_ver.text = "v%s" % ver
	_start_boot()


func _start_boot() -> void:
	var _ok1: bool = AOIApp.flow.go(AOIFlow.Phase.PATCH)
	_status.text = "Mounting spirit packs..."
	await get_tree().process_frame
	if not is_instance_valid(self):
		return

	AOIApp.assets.mount_local_packs()
	_status.text = "Warming sanctum shaders & prefabs..."
	AOIApp.assets.preload_resources(PRELOAD_LIST)
	AOIApp.assets.check_manifest(AOIApp.net.base_url)

	await get_tree().create_timer(0.08).timeout
	if not is_instance_valid(self):
		return

	var _ok2: bool = AOIApp.flow.go(AOIFlow.Phase.LOBBY)
	AOIApp.scene.go_to(LOBBY_PATH)
```

---

#### 3. AOIEngine Gameplay Core (`aoi/gameplay/`)
--- START OF FILE _AOIVerse/aoi/gameplay/attrs.gd ---
```gdscript
class_name AttrSet
extends Node
## Strictly typed Attribute & GameplayTag container.

signal hp_changed(cur: float, max_val: float)
signal stam_changed(cur: float, max_val: float)
signal attr_changed(stat: StringName, val: float)
signal tag_changed(tag: StringName, active: bool)
signal died(killer: Node)

class ModMap extends RefCounted:
	var entries: Dictionary[StringName, float] = {}

@export var base_hp: float = 100.0
@export var base_stam: float = 100.0
@export var base_atk: float = 20.0
@export var base_def: float = 10.0

var hp: float = 100.0
var stam: float = 100.0
var _flat: Dictionary[StringName, ModMap] = {}
var _pct: Dictionary[StringName, ModMap] = {}
var _tags: Dictionary[StringName, int] = {}
var _dead: bool = false


func _ready() -> void:
	reset_pool()


func reset_pool() -> void:
	_dead = false
	_flat.clear()
	_pct.clear()
	_tags.clear()
	var max_hp: float = stat(&"hp")
	var max_st: float = stat(&"stam")
	hp = max_hp
	stam = max_st
	hp_changed.emit(hp, max_hp)
	stam_changed.emit(stam, max_st)


func base_stat(stat_name: StringName) -> float:
	match stat_name:
		&"hp":
			return base_hp
		&"stam":
			return base_stam
		&"atk":
			return base_atk
		&"def":
			return base_def
		_:
			return 0.0


func stat(stat_name: StringName) -> float:
	var b: float = base_stat(stat_name)
	var f_sum: float = 0.0
	var p_sum: float = 0.0

	if _flat.has(stat_name):
		for v: float in _flat[stat_name].entries.values():
			f_sum += v
	if _pct.has(stat_name):
		for v: float in _pct[stat_name].entries.values():
			p_sum += v

	return maxf(0.0, (b + f_sum) * (1.0 + p_sum))


func add_mod(src_id: StringName, stat_name: StringName, flat_val: float, pct_val: float) -> void:
	if not is_zero_approx(flat_val):
		if not _flat.has(stat_name):
			_flat[stat_name] = ModMap.new()
		_flat[stat_name].entries[src_id] = flat_val
	if not is_zero_approx(pct_val):
		if not _pct.has(stat_name):
			_pct[stat_name] = ModMap.new()
		_pct[stat_name].entries[src_id] = pct_val
	attr_changed.emit(stat_name, stat(stat_name))


func remove_mod(src_id: StringName, stat_name: StringName) -> void:
	if _flat.has(stat_name):
		var _ok_f: bool = _flat[stat_name].entries.erase(src_id)
	if _pct.has(stat_name):
		var _ok_p: bool = _pct[stat_name].entries.erase(src_id)
	attr_changed.emit(stat_name, stat(stat_name))


func add_tag(tag: StringName) -> void:
	var prev: int = _tags[tag] if _tags.has(tag) else 0
	var cnt: int = prev + 1
	_tags[tag] = cnt
	if cnt == 1:
		tag_changed.emit(tag, true)


func remove_tag(tag: StringName) -> void:
	if not _tags.has(tag):
		return
	var cnt: int = _tags[tag] - 1
	if cnt <= 0:
		var _erased: bool = _tags.erase(tag)
		tag_changed.emit(tag, false)
	else:
		_tags[tag] = cnt


func has_tag(tag: StringName) -> bool:
	return _tags.has(tag) and _tags[tag] > 0


func take_damage(raw_dmg: float, killer: Node = null) -> float:
	if _dead or has_tag(&"State.Invuln"):
		return 0.0
	var def_val: float = stat(&"def")
	var dmg: float = maxf(1.0, raw_dmg * (100.0 / (100.0 + def_val)))
	hp = maxf(0.0, hp - dmg)
	hp_changed.emit(hp, stat(&"hp"))
	if hp <= 0.0 and not _dead:
		_dead = true
		add_tag(&"State.Dead")
		died.emit(killer)
	return dmg


func heal(amount: float) -> void:
	if _dead or amount <= 0.0:
		return
	var max_hp: float = stat(&"hp")
	hp = minf(max_hp, hp + amount)
	hp_changed.emit(hp, max_hp)


func use_stam(amount: float) -> bool:
	if amount <= 0.0:
		return true
	if stam < amount:
		return false
	stam -= amount
	stam_changed.emit(stam, stat(&"stam"))
	return true


func add_stam(amount: float) -> void:
	if _dead or amount <= 0.0:
		return
	var max_st: float = stat(&"stam")
	stam = minf(max_st, stam + amount)
	stam_changed.emit(stam, max_st)


func is_dead() -> bool:
	return _dead
```

--- START OF FILE _AOIVerse/aoi/gameplay/atmosphere.gd ---
```gdscript
class_name AtmosphereRig
extends Node
## Synchronizes DirectionalLight3D, WorldEnvironment fog/glow, rain particles, and global shader uniforms.

enum Preset {
	CELESTIAL_DUSK,
	JADE_DAYLIGHT,
	STORM_NIGHT,
}

@export var sun_path: NodePath
@export var world_env_path: NodePath
@export var preset: Preset = Preset.CELESTIAL_DUSK
@export var cycle_speed: float = 0.0

var _sun: DirectionalLight3D = null
var _env: WorldEnvironment = null
var _rain: GPUParticles3D = null
var _wetness: float = 0.08
var _overcast: float = 0.14
var _rain_amt: float = 0.0
var _lightning: float = 0.0
var _lightning_cd: float = 4.0
var _sun_dir: Vector3 = Vector3(-0.56, -0.34, -0.75).normalized()
var _sun_col: Color = Color(1.0, 0.78, 0.56, 1.0)
var _fog_col: Color = Color(0.86, 0.62, 0.58, 1.0)
var _wind: Vector4 = Vector4(0.8, 0.6, 1.0, 1.45)


func _ready() -> void:
	_sun = get_node_or_null(sun_path) as DirectionalLight3D
	_env = get_node_or_null(world_env_path) as WorldEnvironment
	_create_rain_rig()
	var saved_p: int = 0
	if AOIApp.config != null:
		saved_p = clampi(AOIApp.config.get_int("graphics", "atmos", int(preset)), 0, 2)
	apply_preset(saved_p as Preset)


func _process(delta: float) -> void:
	if cycle_speed > 0.0 and _sun != null:
		_sun.rotate_y(cycle_speed * delta)
		_sun_dir = -_sun.global_transform.basis.z.normalized()

	if preset == Preset.STORM_NIGHT:
		_lightning_cd -= delta
		if _lightning_cd <= 0.0:
			_lightning = 1.0
			_lightning_cd = randf_range(3.5, 8.5)
	_lightning = maxf(0.0, _lightning - delta * 3.8)
	_push_globals()


func apply_preset(next_preset: Preset) -> void:
	preset = next_preset
	match next_preset:
		Preset.CELESTIAL_DUSK:
			_sun_dir = Vector3(-0.58, -0.34, -0.74).normalized()
			_sun_col = Color(1.0, 0.78, 0.56, 1.0)
			_fog_col = Color(0.84, 0.60, 0.58, 1.0)
			_wind = Vector4(0.82, 0.57, 1.0, 1.35)
			_wetness = 0.05
			_overcast = 0.12
			_rain_amt = 0.0
		Preset.JADE_DAYLIGHT:
			_sun_dir = Vector3(-0.42, -0.78, -0.46).normalized()
			_sun_col = Color(1.0, 0.96, 0.88, 1.0)
			_fog_col = Color(0.62, 0.80, 0.92, 1.0)
			_wind = Vector4(0.70, 0.71, 0.85, 1.25)
			_wetness = 0.0
			_overcast = 0.05
			_rain_amt = 0.0
		Preset.STORM_NIGHT:
			_sun_dir = Vector3(-0.32, -0.48, -0.82).normalized()
			_sun_col = Color(0.56, 0.68, 0.88, 1.0)
			_fog_col = Color(0.20, 0.25, 0.34, 1.0)
			_wind = Vector4(0.92, 0.39, 1.65, 2.2)
			_wetness = 0.88
			_overcast = 0.82
			_rain_amt = 0.92

	if _sun != null:
		var up_v: Vector3 = Vector3.UP if absf(_sun_dir.y) < 0.95 else Vector3.FORWARD
		_sun.look_at_from_position(_sun.global_position, _sun.global_position + _sun_dir, up_v)
		_sun.light_color = _sun_col
		_sun.light_energy = 1.25 if next_preset != Preset.STORM_NIGHT else 0.75

	if _rain != null:
		_rain.emitting = _rain_amt > 0.1
	_push_globals()


func _push_globals() -> void:
	RenderingServer.global_shader_parameter_set(&"global_sun_dir", _sun_dir)
	RenderingServer.global_shader_parameter_set(&"global_sun_color", _sun_col)
	RenderingServer.global_shader_parameter_set(&"global_fog_color", _fog_col)
	RenderingServer.global_shader_parameter_set(&"global_wind_data", _wind)
	RenderingServer.global_shader_parameter_set(
		&"global_weather_data",
		Vector4(_wetness, _overcast, _rain_amt, _lightning)
	)


func _create_rain_rig() -> void:
	var p: GPUParticles3D = GPUParticles3D.new()
	p.name = "StormRain"
	p.amount = 320
	p.lifetime = 0.85
	p.emitting = false
	p.position = Vector3(0.0, 22.0, 0.0)
	p.visibility_aabb = AABB(Vector3(-45.0, -25.0, -45.0), Vector3(90.0, 40.0, 90.0))

	var pm: ParticleProcessMaterial = ParticleProcessMaterial.new()
	pm.emission_shape = ParticleProcessMaterial.EMISSION_SHAPE_BOX
	pm.emission_box_extents = Vector3(36.0, 1.0, 36.0)
	pm.direction = Vector3(-0.2, -1.0, 0.0)
	pm.initial_velocity_min = 26.0
	pm.initial_velocity_max = 32.0
	pm.gravity = Vector3(0.0, -18.0, 0.0)
	p.process_material = pm

	var mat: StandardMaterial3D = StandardMaterial3D.new()
	mat.shading_mode = BaseMaterial3D.SHADING_MODE_UNSHADED
	mat.transparency = BaseMaterial3D.TRANSPARENCY_ALPHA
	mat.albedo_color = Color(0.75, 0.86, 1.0, 0.45)

	var mesh: BoxMesh = BoxMesh.new()
	mesh.size = Vector3(0.02, 0.95, 0.02)
	mesh.material = mat
	p.draw_pass_1 = mesh
	add_child(p)
	_rain = p
```

--- START OF FILE _AOIVerse/aoi/gameplay/dmg_spec.gd ---
```gdscript
class_name DmgSpec
extends RefCounted
## Strictly typed damage payload carrying critical, knockback, and impact normal metadata.

var dmg: float = 0.0
var crit: bool = false
var is_weakspot: bool = false
var src: Node = null
var pos: Vector3 = Vector3.ZERO
var normal: Vector3 = Vector3.UP
var impulse: Vector3 = Vector3.ZERO


static func make(
	amount: float,
	is_crit: bool,
	attacker: Node,
	hit_pos: Vector3 = Vector3.ZERO,
	hit_normal: Vector3 = Vector3.UP,
	knockback: Vector3 = Vector3.ZERO,
	weakspot: bool = false
) -> DmgSpec:
	var s: DmgSpec = DmgSpec.new()
	s.dmg = amount
	s.crit = is_crit
	s.is_weakspot = weakspot
	s.src = attacker
	s.pos = hit_pos
	s.normal = hit_normal
	s.impulse = knockback
	return s
```

--- START OF FILE _AOIVerse/aoi/gameplay/hitbox.gd ---
```gdscript
class_name Hitbox3D
extends Area3D
## Offensive Area3D hitbox producing DmgSpec with team filtering.

@export var base_dmg: float = 25.0
@export var crit_rate: float = 0.15
@export var crit_mult: float = 1.6
@export var knockback_force: float = 6.5
@export var team: int = 0
@export var owner_node: Node = null


func make_spec(weakspot: float = 1.0, target_pos: Vector3 = Vector3.ZERO) -> DmgSpec:
	var is_crit: bool = randf() <= crit_rate
	var amount: float = base_dmg * weakspot * (crit_mult if is_crit else 1.0)
	var src: Node = owner_node if owner_node != null else get_parent()
	var dir: Vector3 = (target_pos - global_position)
	dir.y = 0.0
	var kb: Vector3 = dir.normalized() * knockback_force if not dir.is_zero_approx() else Vector3.ZERO
	return DmgSpec.make(amount, is_crit, src, global_position, Vector3.UP, kb, weakspot > 1.0)
```

--- START OF FILE _AOIVerse/aoi/gameplay/hurtbox.gd ---
```gdscript
class_name Hurtbox3D
extends Area3D
## Defensive Area3D hurtbox handling weakspots, team filtering, I-frames, and DmgSpec.

signal hit_taken(amount: float, crit: bool, src: Node, spec: DmgSpec)

@export var attrs: AttrSet = null
@export var world_ctx: WorldCtx = null
@export var weakspot_mult: float = 1.0
@export var invuln_sec: float = 0.0
@export var team: int = 0

var _invuln_t: float = 0.0


func _ready() -> void:
	if attrs == null:
		attrs = get_parent().get_node_or_null("AttrSet") as AttrSet
	var err: int = area_entered.connect(_on_area)
	if err != OK:
		push_warning("[Hurtbox3D] Connect failed (%d)" % err)


func _process(delta: float) -> void:
	if _invuln_t > 0.0:
		_invuln_t = maxf(0.0, _invuln_t - delta)


func apply_hit(spec: DmgSpec) -> void:
	if _invuln_t > 0.0 or attrs == null or spec == null or attrs.is_dead():
		return
	var is_weak: bool = weakspot_mult > 1.05 or spec.is_weakspot
	var raw: float = spec.dmg * weakspot_mult
	var applied: float = attrs.take_damage(raw, spec.src)
	if applied <= 0.0:
		return

	if invuln_sec > 0.0:
		_invuln_t = invuln_sec

	var final_spec: DmgSpec = DmgSpec.make(
		applied,
		spec.crit or is_weak,
		spec.src,
		spec.pos if not spec.pos.is_zero_approx() else global_position,
		spec.normal,
		spec.impulse,
		is_weak
	)
	hit_taken.emit(applied, final_spec.crit, spec.src, final_spec)
	if world_ctx != null:
		world_ctx.report_damage(spec.src, get_parent(), applied, final_spec.crit, final_spec.pos)


func _on_area(area: Area3D) -> void:
	if area is Hitbox3D:
		var hb: Hitbox3D = area as Hitbox3D
		if hb.owner_node == get_parent() or hb.team == team:
			return
		apply_hit(hb.make_spec(1.0, global_position))
```

--- START OF FILE _AOIVerse/aoi/gameplay/ballistics.gd ---
```gdscript
class_name Ballistics
extends Node3D
## Zero-allocation projectile system powered by RenderingServer MultiMesh RID + Godot 4.8 intersect_ray_into().

signal impact_occurred(pos: Vector3, normal: Vector3, hit_actor: Node, is_crit: bool)

const MAX_SLOTS: int = 512

class Slot extends RefCounted:
	var pos: Vector3 = Vector3.ZERO
	var vel: Vector3 = Vector3.ZERO
	var life: float = 0.0
	var dmg: float = 25.0
	var crit_rate: float = 0.15
	var crit_mult: float = 1.6
	var knockback: float = 4.5
	var team: int = 0
	var src: Node = null
	var mask: int = 1 | (1 << 4)
	var exclude: Array[RID] = []

var _slots: Array[Slot] = []
var _active: int = 0
var _mesh: BoxMesh = null
var _mat: StandardMaterial3D = null
var _mm_rid: RID = RID()
var _inst_rid: RID = RID()
var _ray_query: PhysicsRayQueryParameters3D = PhysicsRayQueryParameters3D.new()
var _ray_res: PhysicsIntersectRayResult3D = PhysicsIntersectRayResult3D.new()


func _ready() -> void:
	_slots.resize(MAX_SLOTS)
	for i: int in MAX_SLOTS:
		_slots[i] = Slot.new()

	_ray_query.collide_with_areas = true
	_ray_query.collide_with_bodies = true

	_mat = StandardMaterial3D.new()
	_mat.shading_mode = BaseMaterial3D.SHADING_MODE_UNSHADED
	_mat.albedo_color = Color(0.55, 0.96, 1.0, 1.0)

	_mesh = BoxMesh.new()
	_mesh.size = Vector3(0.08, 0.08, 0.78)
	_mesh.material = _mat

	_mm_rid = RenderingServer.multimesh_create()
	RenderingServer.multimesh_allocate_data(
		_mm_rid,
		MAX_SLOTS,
		RenderingServer.MULTIMESH_TRANSFORM_3D,
		true,
		false
	)
	RenderingServer.multimesh_set_mesh(_mm_rid, _mesh.get_rid())
	RenderingServer.multimesh_set_visible_instances(_mm_rid, 0)

	_inst_rid = RenderingServer.instance_create()
	RenderingServer.instance_set_base(_inst_rid, _mm_rid)
	RenderingServer.instance_set_scenario(_inst_rid, get_world_3d().scenario)


func _exit_tree() -> void:
	if _inst_rid.is_valid():
		RenderingServer.free_rid(_inst_rid)
		_inst_rid = RID()
	if _mm_rid.is_valid():
		RenderingServer.free_rid(_mm_rid)
		_mm_rid = RID()


func spawn(
	origin: Vector3,
	dir: Vector3,
	speed: float,
	dmg: float,
	life_sec: float,
	src: Node,
	exclude: Array[RID] = [],
	team: int = 0,
	crit_rate: float = 0.15,
	crit_mult: float = 1.6,
	color: Color = Color(0.55, 0.96, 1.0, 1.0),
	knockback: float = 4.5
) -> void:
	if _active >= MAX_SLOTS:
		return
	var d: Vector3 = dir.normalized()
	if d.is_zero_approx():
		return

	var s: Slot = _slots[_active]
	s.pos = origin
	s.vel = d * speed
	s.life = life_sec
	s.dmg = dmg
	s.crit_rate = crit_rate
	s.crit_mult = crit_mult
	s.knockback = knockback
	s.team = team
	s.src = src
	s.exclude = exclude
	RenderingServer.multimesh_instance_set_color(_mm_rid, _active, color)
	_active += 1


func _physics_process(delta: float) -> void:
	if _active == 0:
		RenderingServer.multimesh_set_visible_instances(_mm_rid, 0)
		return

	var space_state: PhysicsDirectSpaceState3D = PhysicsServer3D.space_get_direct_state(get_world_3d().space)
	if space_state == null:
		return

	var i: int = 0
	while i < _active:
		var s: Slot = _slots[i]
		s.life -= delta
		if s.life <= 0.0:
			_remove_slot(i)
			continue

		var next_pos: Vector3 = s.pos + s.vel * delta
		_ray_query.from = s.pos
		_ray_query.to = next_pos
		_ray_query.collision_mask = s.mask
		_ray_query.exclude = s.exclude

		if space_state.intersect_ray_into(_ray_query, _ray_res):
			var col_obj: Object = _ray_res.get_collider()
			var hit_pos: Vector3 = _ray_res.get_position()
			var hit_nrm: Vector3 = _ray_res.get_normal()
			var hit_node: Node = col_obj as Node if col_obj is Node else null
			var is_crit: bool = randf() <= s.crit_rate

			if col_obj is Hurtbox3D:
				var hb: Hurtbox3D = col_obj as Hurtbox3D
				if hb.team == s.team:
					s.pos = next_pos + s.vel.normalized() * 0.05
					i += 1
					continue
				var final_dmg: float = s.dmg * (s.crit_mult if is_crit else 1.0)
				var kb_vec: Vector3 = s.vel.normalized() * s.knockback
				hb.apply_hit(DmgSpec.make(final_dmg, is_crit, s.src, hit_pos, hit_nrm, kb_vec))
				hit_node = hb.get_parent()
				is_crit = is_crit or hb.weakspot_mult > 1.05

			impact_occurred.emit(hit_pos, hit_nrm, hit_node, is_crit)
			_remove_slot(i)
			continue

		s.pos = next_pos
		var d: Vector3 = s.vel.normalized()
		var up_v: Vector3 = Vector3.FORWARD if absf(d.y) > 0.98 else Vector3.UP
		var xf: Transform3D = Transform3D(Basis.looking_at(d, up_v), s.pos)
		RenderingServer.multimesh_instance_set_transform(_mm_rid, i, xf)
		i += 1

	RenderingServer.multimesh_set_visible_instances(_mm_rid, _active)


func _remove_slot(idx: int) -> void:
	_active -= 1
	if idx < _active:
		var tmp: Slot = _slots[idx]
		_slots[idx] = _slots[_active]
		_slots[_active] = tmp
```

--- START OF FILE _AOIVerse/aoi/gameplay/cam_rig.gd ---
```gdscript
class_name CamRig
extends Node3D
## Third-person SpringArm CamRig with shoulder offset, aim FOV, recoil recovery, sinusoidal shake, and convergence raycast.

@export var sensitivity: float = 0.0036
@export var min_pitch: float = -58.0
@export var max_pitch: float = 68.0
@export var base_fov: float = 72.0
@export var aim_fov: float = 52.0
@export var sprint_fov: float = 82.0
@export var flight_fov: float = 88.0
@export var shoulder_offset: Vector3 = Vector3(0.55, 0.18, 0.0)
@export var aim_shoulder_offset: Vector3 = Vector3(0.75, 0.12, 0.0)
@export var fov_speed: float = 11.0
@export var recoil_recover_speed: float = 10.0

@onready var _arm: SpringArm3D = $SpringArm3D
@onready var _cam: Camera3D = $SpringArm3D/Camera3D

var _yaw: float = 0.0
var _pitch: float = -10.0
var _recoil_v: float = 0.0
var _recoil_h: float = 0.0
var _target_fov: float = 72.0
var _target_shoulder: Vector3 = Vector3(0.55, 0.18, 0.0)
var _trauma: float = 0.0
var _shake_t: float = 0.0
var _aim_query: PhysicsRayQueryParameters3D = PhysicsRayQueryParameters3D.new()
var _aim_res: PhysicsIntersectRayResult3D = PhysicsIntersectRayResult3D.new()


func _ready() -> void:
	_target_fov = base_fov
	_target_shoulder = shoulder_offset
	if _cam != null:
		_cam.fov = base_fov
	var p: Node = get_parent()
	if _arm != null and p is CollisionObject3D:
		_arm.add_excluded_object((p as CollisionObject3D).get_rid())
	_aim_query.collision_mask = 1 | (1 << 4)
	_aim_query.collide_with_areas = true
	_aim_query.collide_with_bodies = true
	_apply_angles()


func _process(delta: float) -> void:
	if _cam != null and not is_equal_approx(_cam.fov, _target_fov):
		_cam.fov = lerpf(_cam.fov, _target_fov, clampf(delta * fov_speed, 0.0, 1.0))

	if _arm != null:
		_arm.position = _arm.position.lerp(_target_shoulder, clampf(delta * 12.0, 0.0, 1.0))

	if not is_zero_approx(_recoil_v) or not is_zero_approx(_recoil_h):
		_recoil_v = lerpf(_recoil_v, 0.0, clampf(delta * recoil_recover_speed, 0.0, 1.0))
		_recoil_h = lerpf(_recoil_h, 0.0, clampf(delta * recoil_recover_speed, 0.0, 1.0))
		_apply_angles()

	if _trauma > 0.0 and _cam != null:
		_trauma = maxf(0.0, _trauma - delta * 2.4)
		_shake_t += delta * 42.0
		var mag: float = _trauma * _trauma * 0.18
		_cam.h_offset = sin(_shake_t) * mag
		_cam.v_offset = cos(_shake_t * 1.37) * mag
	elif _cam != null:
		_cam.h_offset = 0.0
		_cam.v_offset = 0.0


func rotate_look(delta_px: Vector2) -> void:
	var user_sens: float = 1.0
	var inv_y: float = 1.0
	if AOIApp.config != null:
		user_sens = AOIApp.config.get_float("controls", "sens", 1.0)
		if AOIApp.config.get_bool("controls", "invert_y", false):
			inv_y = -1.0

	var eff_sens: float = sensitivity * clampf(user_sens, 0.2, 3.0)
	_yaw -= delta_px.x * eff_sens
	_pitch = clampf(_pitch - rad_to_deg(delta_px.y * eff_sens) * inv_y, min_pitch, max_pitch)
	_apply_angles()


func set_aiming(active: bool) -> void:
	_target_fov = aim_fov if active else base_fov
	_target_shoulder = aim_shoulder_offset if active else shoulder_offset


func set_fov(fov_deg: float) -> void:
	_target_fov = clampf(fov_deg, 30.0, 110.0)


func reset_fov() -> void:
	_target_fov = base_fov
	_target_shoulder = shoulder_offset


func add_recoil(v_deg: float, h_deg: float) -> void:
	_recoil_v = clampf(_recoil_v + v_deg, -12.0, 14.0)
	_recoil_h = clampf(_recoil_h + randf_range(-h_deg, h_deg), -8.0, 8.0)
	_apply_angles()


func add_shake(amount: float) -> void:
	_trauma = clampf(_trauma + amount, 0.0, 1.0)


func get_aim_point(max_dist: float, exclude: Array[RID]) -> Vector3:
	if _cam == null:
		return global_position - global_transform.basis.z * max_dist
	var cam_pos: Vector3 = _cam.global_position
	var cam_fwd: Vector3 = -_cam.global_transform.basis.z.normalized()
	var space_state: PhysicsDirectSpaceState3D = PhysicsServer3D.space_get_direct_state(get_world_3d().space)
	if space_state != null:
		_aim_query.from = cam_pos + cam_fwd * 1.2
		_aim_query.to = cam_pos + cam_fwd * max_dist
		_aim_query.exclude = exclude
		if space_state.intersect_ray_into(_aim_query, _aim_res):
			return _aim_res.get_position()
	return cam_pos + cam_fwd * max_dist


func get_aim_direction(from_muzzle: Vector3, max_dist: float, exclude: Array[RID]) -> Vector3:
	var tgt: Vector3 = get_aim_point(max_dist, exclude)
	var dir: Vector3 = (tgt - from_muzzle).normalized()
	return dir if not dir.is_zero_approx() else (-global_transform.basis.z.normalized())


func _apply_angles() -> void:
	rotation.y = _yaw + deg_to_rad(_recoil_h)
	if _arm != null:
		_arm.rotation_degrees.x = clampf(_pitch + _recoil_v, min_pitch, max_pitch)
```

--- START OF FILE _AOIVerse/aoi/gameplay/pawn.gd ---
```gdscript
class_name Pawn
extends CharacterBody3D
## Controllable CharacterBody3D Pawn supporting StateMachine, Weapon, SwordFlight, Melee, Skills, and AI/Player modes.

signal weapon_changed(wpn: Weapon)
signal skill_cooldown_changed(rem: float, total: float)
signal flight_toggled(active: bool)

@export var char_data: CharData = null
@export var weapon_data: WeaponData = null
@export var team: int = 0
@export var move_speed: float = 7.0
@export var sprint_speed: float = 10.2
@export var flight_speed: float = 17.0
@export var jump_vel: float = 9.0
@export var turn_speed: float = 14.0

@onready var attrs: AttrSet = get_node_or_null("AttrSet") as AttrSet
@onready var fsm: StateMachine = get_node_or_null("StateMachine") as StateMachine
@onready var cam_rig: CamRig = get_node_or_null("CamRig") as CamRig
@onready var visual: Node3D = get_node_or_null("Visual") as Node3D
@onready var weapon: Weapon = get_node_or_null("Weapon") as Weapon

var _world: WorldCtx = null
var _gravity: float = 24.0
var _intent: Vector2 = Vector2.ZERO
var _world_intent: Vector2 = Vector2.ZERO
var _use_world_intent: bool = false
var _sprinting: bool = false
var _aiming: bool = false
var _firing_held: bool = false
var _flying: bool = false
var _jump_buf_t: float = 0.0
var _coyote_t: float = 0.0
var _dash_cd_t: float = 0.0
var _skill_cd_t: float = 0.0
var _melee_cd_t: float = 0.0
var _hit_flash_t: float = 0.0
var _exclude_rids: Array[RID] = []
var _meshes: Array[MeshInstance3D] = []
var _blob_shadow: MeshInstance3D = null
var _flying_sword: Node3D = null
var _flight_trail: Trail3D = null


func _ready() -> void:
	if AOIApp.config != null and AOIApp.config.game_cfg != null:
		_gravity = AOIApp.config.game_cfg.gravity

	_collect_rids_and_meshes(self)
	_apply_char_and_weapon_data()
	_setup_blob_shadow()
	_setup_flying_sword()

	if attrs != null:
		var err_d: int = attrs.died.connect(_on_died)
		if err_d != OK:
			push_warning("[Pawn] Connect died failed (%d)" % err_d)

	for hb: Hurtbox3D in _find_hurtboxes(self):
		hb.attrs = attrs
		hb.team = team
		hb.world_ctx = _world
		var err_h: int = hb.hit_taken.connect(_on_hit_taken)
		if err_h != OK:
			push_warning("[Pawn] Connect hurtbox failed (%d)" % err_h)


func _process(delta: float) -> void:
	if _jump_buf_t > 0.0:
		_jump_buf_t = maxf(0.0, _jump_buf_t - delta)
	if _dash_cd_t > 0.0:
		_dash_cd_t = maxf(0.0, _dash_cd_t - delta)
	if _melee_cd_t > 0.0:
		_melee_cd_t = maxf(0.0, _melee_cd_t - delta)
	if _skill_cd_t > 0.0:
		_skill_cd_t = maxf(0.0, _skill_cd_t - delta)
		var total_cd: float = AOIApp.config.game_cfg.skill_cooldown_sec if (AOIApp.config != null and AOIApp.config.game_cfg != null) else 4.5
		skill_cooldown_changed.emit(_skill_cd_t, total_cd)

	if _hit_flash_t > 0.0:
		_hit_flash_t = maxf(0.0, _hit_flash_t - delta * 6.5)
		_set_hit_flash(_hit_flash_t)

	if _firing_held and not is_dead():
		fire_primary()

	if not _sprinting and not _flying and attrs != null and not is_dead():
		attrs.add_stam(16.0 * delta)

	_update_blob_shadow()


func bind_world(ctx: WorldCtx) -> void:
	_world = ctx
	for hb: Hurtbox3D in _find_hurtboxes(self):
		hb.world_ctx = ctx


func configure_loadout(c_data: CharData, w_data: WeaponData) -> void:
	if c_data != null:
		char_data = c_data
	if w_data != null:
		weapon_data = w_data
	_apply_char_and_weapon_data()


func set_intent(dir: Vector2) -> void:
	_use_world_intent = false
	_intent = dir.limit_length(1.0)


func set_world_intent(dir: Vector2) -> void:
	_use_world_intent = true
	_world_intent = dir.limit_length(1.0)


func set_sprinting(active: bool) -> void:
	_sprinting = active


func set_aiming(active: bool) -> void:
	_aiming = active
	if cam_rig != null:
		cam_rig.set_aiming(active)


func set_firing_held(held: bool) -> void:
	_firing_held = held


func jump() -> void:
	if is_dead():
		return
	var buf_sec: float = AOIApp.config.game_cfg.jump_buffer_sec if (AOIApp.config != null and AOIApp.config.game_cfg != null) else 0.14
	_jump_buf_t = buf_sec


func trigger_dash() -> void:
	if is_dead() or _dash_cd_t > 0.0 or fsm == null:
		return
	var cost: float = char_data.dash_cost if char_data != null else 20.0
	if attrs != null and not attrs.use_stam(cost):
		return
	_dash_cd_t = AOIApp.config.game_cfg.dash_cooldown_sec if (AOIApp.config != null and AOIApp.config.game_cfg != null) else 0.75
	fsm.go_to(&"Dash", {&"dir": compute_desired_move_dir()})


func toggle_flight() -> void:
	if is_dead() or fsm == null:
		return
	if _flying:
		set_flying(false)
		fsm.go_to(&"Air")
	else:
		if attrs != null and not attrs.use_stam(12.0):
			return
		set_flying(true)
		fsm.go_to(&"Flight")


func set_flying(active: bool) -> void:
	_flying = active
	if is_instance_valid(_flying_sword):
		_flying_sword.visible = active
	if is_instance_valid(_flight_trail):
		_flight_trail.active = active
		if not active:
			_flight_trail.clear()
	if cam_rig != null:
		cam_rig.set_fov(cam_rig.flight_fov if active else cam_rig.base_fov)
	flight_toggled.emit(active)


func is_flying() -> bool:
	return _flying


func reload_weapon() -> void:
	if weapon != null and not is_dead():
		weapon.reload()


func fire_primary() -> void:
	if is_dead() or _world == null or _world.ballistics == null:
		return
	if weapon != null:
		if not weapon.try_fire():
			return
	_spawn_weapon_projectiles()


func trigger_skill_volley() -> void:
	if is_dead() or _skill_cd_t > 0.0 or _world == null or _world.ballistics == null:
		return
	if attrs != null and not attrs.use_stam(25.0):
		return
	var total_cd: float = AOIApp.config.game_cfg.skill_cooldown_sec if (AOIApp.config != null and AOIApp.config.game_cfg != null) else 4.5
	_skill_cd_t = total_cd
	skill_cooldown_changed.emit(_skill_cd_t, total_cd)

	var atk_val: float = attrs.stat(&"atk") if attrs != null else 100.0
	var dmg: float = atk_val * 0.72
	var base_dir: Vector3 = get_aim_dir()
	var origin: Vector3 = get_muzzle_position()
	for idx: int in 7:
		var ang: float = (float(idx) - 3.0) * 0.075
		var d: Vector3 = base_dir.rotated(Vector3.UP, ang).normalized()
		var off: Vector3 = Vector3(float(idx - 3) * 0.35, 0.25 + absf(float(idx - 3)) * 0.12, 0.0)
		_world.ballistics.spawn(
			origin + off,
			d,
			105.0,
			dmg,
			2.0,
			self,
			_exclude_rids,
			team,
			0.30,
			1.8,
			Color(1.0, 0.85, 0.35, 1.0),
			7.5
		)
	if cam_rig != null:
		cam_rig.add_shake(0.24)
	if AOIApp.audio != null:
		AOIApp.audio.play_sfx_3d_id(&"skill", global_position)


func trigger_melee_slash() -> void:
	if is_dead() or _melee_cd_t > 0.0:
		return
	_melee_cd_t = 0.55
	var fwd: Vector3 = -visual.global_transform.basis.z if visual != null else -global_transform.basis.z
	var slash_pos: Vector3 = global_position + Vector3(0.0, 1.05, 0.0) + fwd * 1.4
	if AOIApp.audio != null:
		AOIApp.audio.play_sfx_3d_id(&"sword_slash", slash_pos)
	if cam_rig != null:
		cam_rig.add_shake(0.14)

	var atk_val: float = attrs.stat(&"atk") if attrs != null else 100.0
	var dmg: float = atk_val * 1.35
	var space_state: PhysicsDirectSpaceState3D = PhysicsServer3D.space_get_direct_state(get_world_3d().space)
	if space_state == null:
		return
	var shape: SphereShape3D = SphereShape3D.new()
	shape.radius = 2.6
	var params: PhysicsShapeQueryParameters3D = PhysicsShapeQueryParameters3D.new()
	params.shape = shape
	params.transform = Transform3D(Basis.IDENTITY, slash_pos)
	params.collision_mask = 1 << 4
	params.collide_with_areas = true
	params.collide_with_bodies = false
	params.exclude = _exclude_rids

	var hits: Array[Dictionary] = space_state.intersect_shape(params, 8)
	var hit_actors: Array[Node] = []
	for h: Dictionary in hits:
		var col: Variant = h.get("collider", null)
		if col is Hurtbox3D:
			var hb: Hurtbox3D = col as Hurtbox3D
			var actor_parent: Node = hb.get_parent()
			if hb.team == team or hit_actors.has(actor_parent):
				continue
			hit_actors.append(actor_parent)
			var kb: Vector3 = (hb.global_position - global_position).normalized() * 12.0
			hb.apply_hit(DmgSpec.make(dmg, randf() <= 0.25, self, hb.global_position, Vector3.UP, kb))


func look_delta(delta_px: Vector2) -> void:
	if cam_rig != null:
		cam_rig.rotate_look(delta_px)


func is_dead() -> bool:
	return attrs != null and attrs.is_dead()


func apply_knockback(impulse: Vector3) -> void:
	velocity += impulse


func compute_desired_move_dir() -> Vector3:
	if _use_world_intent:
		return Vector3(_world_intent.x, 0.0, _world_intent.y).normalized()
	var cam_basis: Basis = cam_rig.global_transform.basis if cam_rig != null else global_transform.basis
	var d: Vector3 = cam_basis * Vector3(_intent.x, 0.0, _intent.y)
	d.y = 0.0
	return d.normalized()


func get_flight_move_dir() -> Vector3:
	if cam_rig == null:
		return compute_desired_move_dir()
	var fwd: Vector3 = -cam_rig.global_transform.basis.z
	var right: Vector3 = cam_rig.global_transform.basis.x
	var pitch_dir: Vector3 = fwd
	var arm: SpringArm3D = cam_rig.get_node_or_null("SpringArm3D") as SpringArm3D
	if arm != null:
		pitch_dir = -arm.global_transform.basis.z
	var raw: Vector3 = right * _intent.x + pitch_dir * (-_intent.y)
	return raw.normalized()


func consume_jump_buffer() -> bool:
	if _jump_buf_t > 0.0 and (is_on_floor() or _coyote_t > 0.0):
		_jump_buf_t = 0.0
		_coyote_t = 0.0
		velocity.y = jump_vel
		if AOIApp.audio != null:
			AOIApp.audio.play_sfx_3d_id(&"jump", global_position)
		return true
	return false


func update_coyote(delta: float) -> void:
	if is_on_floor():
		var c_sec: float = AOIApp.config.game_cfg.coyote_sec if (AOIApp.config != null and AOIApp.config.game_cfg != null) else 0.14
		_coyote_t = c_sec
	elif _coyote_t > 0.0:
		_coyote_t = maxf(0.0, _coyote_t - delta)


func step_ground_motion(delta: float, speed_scale: float = 1.0) -> void:
	var move_dir: Vector3 = compute_desired_move_dir()
	var target_spd: float = (sprint_speed if _sprinting else move_speed) * speed_scale
	if _aiming:
		target_spd *= 0.68

	if not move_dir.is_zero_approx():
		velocity.x = lerpf(velocity.x, move_dir.x * target_spd, clampf(delta * 14.0, 0.0, 1.0))
		velocity.z = lerpf(velocity.z, move_dir.z * target_spd, clampf(delta * 14.0, 0.0, 1.0))
		rotate_visual_toward(move_dir, delta)
	else:
		velocity.x = move_toward(velocity.x, 0.0, target_spd * delta * 8.5)
		velocity.z = move_toward(velocity.z, 0.0, target_spd * delta * 8.5)

	if not is_on_floor():
		velocity.y -= _gravity * delta
	var _hit: bool = move_and_slide()


func rotate_visual_toward(dir: Vector3, delta: float) -> void:
	if visual == null or dir.is_zero_approx():
		return
	var flat: Vector3 = Vector3(dir.x, 0.0, dir.z)
	if flat.is_zero_approx():
		return
	var yaw: float = atan2(-flat.x, -flat.z)
	visual.rotation.y = lerp_angle(visual.rotation.y, yaw, clampf(delta * turn_speed, 0.0, 1.0))


func get_muzzle_position() -> Vector3:
	if weapon != null and weapon.muzzle != null:
		return weapon.muzzle.global_position
	var fwd: Vector3 = -cam_rig.global_transform.basis.z if cam_rig != null else -global_transform.basis.z
	return global_position + Vector3(0.0, 1.38, 0.0) + fwd * 0.65


func get_aim_dir() -> Vector3:
	var muzzle_pos: Vector3 = get_muzzle_position()
	var max_r: float = weapon.data.range_m if (weapon != null and weapon.data != null) else 130.0
	if cam_rig != null:
		var dir: Vector3 = cam_rig.get_aim_direction(muzzle_pos, max_r, _exclude_rids)
		return _apply_aim_assist(muzzle_pos, dir)
	return (-global_transform.basis.z).normalized()


func on_pool_spawn() -> void:
	_intent = Vector2.ZERO
	_world_intent = Vector2.ZERO
	_firing_held = false
	_flying = false
	_hit_flash_t = 0.0
	_set_hit_flash(0.0)
	velocity = Vector3.ZERO
	if attrs != null:
		attrs.reset_pool()
	if fsm != null:
		fsm.go_to(&"Move")


func on_pool_despawn() -> void:
	_intent = Vector2.ZERO
	_world_intent = Vector2.ZERO
	_firing_held = false
	set_flying(false)
	velocity = Vector3.ZERO


func _spawn_weapon_projectiles() -> void:
	var w_data: WeaponData = weapon.data if (weapon != null and weapon.data != null) else weapon_data
	var origin: Vector3 = get_muzzle_position()
	var base_dir: Vector3 = get_aim_dir()
	var proj_spd: float = w_data.proj_speed if w_data != null else 115.0
	var range_m: float = w_data.range_m if w_data != null else 140.0
	var base_dmg: float = w_data.dmg if w_data != null else 34.0
	var atk_scale: float = (attrs.stat(&"atk") / 100.0) if attrs != null else 1.0
	var dmg: float = base_dmg * maxf(0.5, atk_scale)
	var crit_r: float = w_data.crit_rate if w_data != null else 0.18
	var crit_m: float = w_data.crit_mult if w_data != null else 1.65
	var spread_rad: float = deg_to_rad(w_data.spread_deg if w_data != null else 0.6)
	var p_col: Color = w_data.proj_color if w_data != null else Color(0.45, 0.94, 1.0, 1.0)
	var pellets: int = w_data.burst_count if (w_data != null and w_data.mode == WeaponData.FireMode.BURST) else 1

	for i: int in pellets:
		var sx: float = randf_range(-spread_rad, spread_rad)
		var sy: float = randf_range(-spread_rad, spread_rad)
		var shot_dir: Vector3 = base_dir.rotated(Vector3.UP, sx).rotated(Vector3.RIGHT, sy).normalized()
		_world.ballistics.spawn(
			origin,
			shot_dir,
			proj_spd,
			dmg,
			range_m / maxf(10.0, proj_spd),
			self,
			_exclude_rids,
			team,
			crit_r,
			crit_m,
			p_col,
			4.0
		)

	if cam_rig != null:
		var rv: float = w_data.recoil_v if w_data != null else 1.1
		var rh: float = w_data.recoil_h if w_data != null else 0.4
		cam_rig.add_recoil(rv, rh)
		cam_rig.add_shake(0.11)

	if AOIApp.audio != null:
		AOIApp.audio.play_sfx_3d_id(&"shot", origin, 0.08, -4.0)


func _apply_aim_assist(origin: Vector3, raw_dir: Vector3) -> Vector3:
	if _world == null or AOIApp.config == null or AOIApp.config.game_cfg == null:
		return raw_dir
	if not AOIApp.config.get_bool("controls", "aim_assist", AOIApp.config.game_cfg.aim_assist):
		return raw_dir
	var power: float = AOIApp.config.game_cfg.aim_assist_power
	var best_dir: Vector3 = raw_dir
	var best_dot: float = 0.965

	for actor_node: Node in _world.actors():
		if not is_instance_valid(actor_node) or actor_node == self or not (actor_node is Pawn):
			continue
		var other: Pawn = actor_node as Pawn
		if other.team == team or other.is_dead():
			continue
		var target_pt: Vector3 = other.global_position + Vector3(0.0, 1.15, 0.0)
		var to_tgt: Vector3 = (target_pt - origin).normalized()
		var d: float = raw_dir.dot(to_tgt)
		if d > best_dot:
			best_dot = d
			best_dir = raw_dir.slerp(to_tgt, clampf(power, 0.0, 0.6)).normalized()
	return best_dir


func _apply_char_and_weapon_data() -> void:
	if char_data != null:
		move_speed = char_data.move_speed
		sprint_speed = char_data.sprint_speed
		flight_speed = char_data.flight_speed
		if attrs != null:
			attrs.base_hp = char_data.base_hp
			attrs.base_stam = char_data.base_stam
			attrs.base_atk = char_data.base_atk
			attrs.base_def = char_data.base_def
			attrs.reset_pool()
		_tint_character_robe(char_data.primary_color)

	if weapon != null:
		if weapon_data != null:
			weapon.set_weapon_data(weapon_data)
		elif char_data != null and not char_data.default_weapon_id.is_empty():
			var w: WeaponData = AOIApp.data.get_weapon(char_data.default_weapon_id)
			if w != null:
				weapon_data = w
				weapon.set_weapon_data(w)
		weapon_changed.emit(weapon)


func _tint_character_robe(col: Color) -> void:
	if visual == null:
		return
	for child: Node in visual.get_children():
		if child is MeshInstance3D:
			var mi: MeshInstance3D = child as MeshInstance3D
			var mat: Material = mi.get_active_material(0)
			if mat is ShaderMaterial:
				(mat as ShaderMaterial).set_shader_parameter(&"tint_color", col)


func _on_hit_taken(_amount: float, _crit: bool, _src: Node, spec: DmgSpec) -> void:
	_hit_flash_t = 1.0
	_set_hit_flash(1.0)
	if spec != null and not spec.impulse.is_zero_approx():
		apply_knockback(spec.impulse)
	if AOIApp.audio != null:
		var cue: StringName = &"hit_crit" if (spec != null and spec.crit) else &"hit_body"
		AOIApp.audio.play_sfx_3d_id(cue, global_position)


func _on_died(killer: Node) -> void:
	set_firing_held(false)
	set_flying(false)
	if fsm != null:
		fsm.go_to(&"Dead")
	if _world != null:
		_world.report_defeat(self, killer)


func _set_hit_flash(val: float) -> void:
	for mi: MeshInstance3D in _meshes:
		if is_instance_valid(mi):
			mi.set_instance_shader_parameter(&"hit_flash", val)


func _collect_rids_and_meshes(node: Node) -> void:
	if node is CollisionObject3D:
		_exclude_rids.append((node as CollisionObject3D).get_rid())
	if node is MeshInstance3D:
		_meshes.append(node as MeshInstance3D)
	for c: Node in node.get_children():
		_collect_rids_and_meshes(c)


func _find_hurtboxes(node: Node) -> Array[Hurtbox3D]:
	var out: Array[Hurtbox3D] = []
	for c: Node in node.get_children():
		if c is Hurtbox3D:
			out.append(c as Hurtbox3D)
		out.append_array(_find_hurtboxes(c))
	return out


func _setup_blob_shadow() -> void:
	var shd: Shader = ResourceLoader.load("res://assets/shaders/blob_shadow.gdshader") as Shader
	if shd == null:
		return
	var mat: ShaderMaterial = ShaderMaterial.new()
	mat.shader = shd
	var q: QuadMesh = QuadMesh.new()
	q.size = Vector2(1.45, 1.45)
	q.orientation = PlaneMesh.FACE_Y
	q.material = mat
	var mi: MeshInstance3D = MeshInstance3D.new()
	mi.name = "BlobShadow"
	mi.mesh = q
	mi.position = Vector3(0.0, 0.04, 0.0)
	mi.cast_shadow = GeometryInstance3D.SHADOW_CASTING_SETTING_OFF
	add_child(mi)
	_blob_shadow = mi


func _update_blob_shadow() -> void:
	if _blob_shadow == null:
		return
	var space_state: PhysicsDirectSpaceState3D = PhysicsServer3D.space_get_direct_state(get_world_3d().space)
	if space_state == null:
		return
	var q: PhysicsRayQueryParameters3D = PhysicsRayQueryParameters3D.create(
		global_position + Vector3(0.0, 0.3, 0.0),
		global_position + Vector3(0.0, -18.0, 0.0),
		1
	)
	var hit: Dictionary = space_state.intersect_ray(q)
	if hit.is_empty():
		_blob_shadow.visible = false
		return
	var pos_v: Variant = hit.get("position", global_position)
	if pos_v is Vector3:
		var gpos: Vector3 = pos_v
		var h: float = maxf(0.0, global_position.y - gpos.y)
		_blob_shadow.visible = true
		_blob_shadow.global_position = gpos + Vector3(0.0, 0.03, 0.0)
		var sc: float = clampf(1.0 - h * 0.045, 0.35, 1.0)
		_blob_shadow.scale = Vector3(sc, 1.0, sc)


func _setup_flying_sword() -> void:
	var sword_root: Node3D = Node3D.new()
	sword_root.name = "FlyingSword"
	sword_root.visible = false
	sword_root.position = Vector3(0.0, 0.08, 0.0)
	add_child(sword_root)
	_flying_sword = sword_root

	var blade_mesh: BoxMesh = BoxMesh.new()
	blade_mesh.size = Vector3(0.24, 0.06, 2.35)
	var energy_shd: Shader = ResourceLoader.load("res://assets/shaders/energy.gdshader") as Shader
	if energy_shd != null:
		var sm: ShaderMaterial = ShaderMaterial.new()
		sm.shader = energy_shd
		sm.set_shader_parameter(&"core_color", Color(0.92, 0.99, 1.0, 1.0))
		sm.set_shader_parameter(&"edge_color", Color(0.24, 0.80, 1.0, 1.0))
		blade_mesh.material = sm

	var blade_mi: MeshInstance3D = MeshInstance3D.new()
	blade_mi.mesh = blade_mesh
	sword_root.add_child(blade_mi)

	var trail: Trail3D = Trail3D.new()
	trail.name = "SwordTrail"
	trail.active = false
	trail.lifetime = 0.45
	trail.segment_size = 0.15
	trail.width = 0.55
	trail.color = Color(0.38, 0.88, 1.0, 0.85)
	trail.position = Vector3(0.0, 0.0, 1.1)
	sword_root.add_child(trail)
	_flight_trail = trail
```

--- START OF FILE _AOIVerse/aoi/gameplay/world.gd ---
```gdscript
class_name WorldCtx
extends Node
## Level-scoped runtime context owning ObjectPool, Ballistics, GameMode, and Actor Registry.

signal dmg_reported(src: Node, tgt: Node, amount: float, crit: bool, pos: Vector3)
signal pawn_defeated(pawn: Node, killer: Node)
signal player_spawned(pawn: Pawn)

@export var mode_path: NodePath
@export var pool_path: NodePath
@export var ballistics_path: NodePath

var mode: GameMode = null
var pool: ObjectPool = null
var ballistics: Ballistics = null
var _actors: Array[Node] = []


func _ready() -> void:
	mode = get_node_or_null(mode_path) as GameMode
	pool = get_node_or_null(pool_path) as ObjectPool
	ballistics = get_node_or_null(ballistics_path) as Ballistics

	if pool == null:
		pool = ObjectPool.new()
		pool.name = "Pool"
		add_child(pool)
	if ballistics == null:
		ballistics = Ballistics.new()
		ballistics.name = "Ballistics"
		add_child(ballistics)


func add_actor(actor: Node) -> void:
	if actor != null and not _actors.has(actor):
		_actors.append(actor)


func remove_actor(actor: Node) -> void:
	_actors.erase(actor)


func actors() -> Array[Node]:
	return _actors


func report_damage(src: Node, tgt: Node, amount: float, crit: bool, pos: Vector3) -> void:
	dmg_reported.emit(src, tgt, amount, crit, pos)


func report_defeat(pawn: Node, killer: Node) -> void:
	remove_actor(pawn)
	pawn_defeated.emit(pawn, killer)


func register_player(pawn: Pawn) -> void:
	add_actor(pawn)
	player_spawned.emit(pawn)
```

--- START OF FILE _AOIVerse/aoi/gameplay/mode.gd ---
```gdscript
class_name GameMode
extends Node
## Base Match GameMode managing match phases and Pawn spawning.

signal phase_changed(prev_phase: Phase, next_phase: Phase)

enum Phase {
	WAIT,
	WARMUP,
	ACTIVE,
	POST,
}

@export var world_ctx: WorldCtx = null
@export var pawn_scene: PackedScene = null
@export var spawn_point: Marker3D = null
@export var warmup_sec: float = 0.4

var phase: Phase = Phase.WAIT
var _timer: float = 0.0


func _ready() -> void:
	if world_ctx == null:
		world_ctx = get_parent() as WorldCtx
	_on_mode_ready()


func _process(delta: float) -> void:
	if phase == Phase.WARMUP:
		_timer += delta
		if _timer >= warmup_sec:
			set_phase(Phase.ACTIVE)


func start_match() -> void:
	set_phase(Phase.WARMUP)


func set_phase(next_phase: Phase) -> void:
	if phase == next_phase:
		return
	var prev: Phase = phase
	phase = next_phase
	_timer = 0.0
	if next_phase == Phase.ACTIVE:
		_on_match_active()
	phase_changed.emit(prev, next_phase)


func spawn_player(ctrl: BaseCtrl, parent_node: Node) -> Pawn:
	if pawn_scene == null or parent_node == null:
		return null
	var node: Node = pawn_scene.instantiate()
	if not (node is Pawn):
		node.queue_free()
		return null

	var p: Pawn = node as Pawn
	if spawn_point != null:
		p.global_transform = spawn_point.global_transform
	p.bind_world(world_ctx)
	parent_node.add_child(p)
	if ctrl != null:
		ctrl.possess(p)
	if world_ctx != null:
		world_ctx.register_player(p)
	return p


func _on_mode_ready() -> void:
	pass


func _on_match_active() -> void:
	pass
```

---

#### 4. Game Layer: Pawn States, Combat, Controllers, VFX, Sanctum Builder, Match & UI
--- START OF FILE _AOIVerse/game/pawn/states/state_move.gd ---
```gdscript
class_name StateMove
extends State
## Grounded locomotion state handling movement, jump initiation, and air transition.


func physics_update(delta: float) -> void:
	var p: Pawn = actor as Pawn
	if p == null:
		return
	p.update_coyote(delta)
	if p.consume_jump_buffer():
		fsm.go_to(&"Air")
		return
	p.step_ground_motion(delta, 1.0)
	if not p.is_on_floor():
		fsm.go_to(&"Air")
```

--- START OF FILE _AOIVerse/game/pawn/states/state_air.gd ---
```gdscript
class_name StateAir
extends State
## Airborne state supporting coyote time, air control, and SwordFlight entry.


func physics_update(delta: float) -> void:
	var p: Pawn = actor as Pawn
	if p == null:
		return
	p.update_coyote(delta)
	var _jumped: bool = p.consume_jump_buffer()
	p.step_ground_motion(delta, 0.88)
	if p.is_on_floor() and p.velocity.y <= 0.1:
		fsm.go_to(&"Move")
```

--- START OF FILE _AOIVerse/game/pawn/states/state_dash.gd ---
```gdscript
class_name StateDash
extends State
## Burst spirit-step dash with brief invulnerability frames.

const DASH_DUR: float = 0.22
const DASH_SPEED: float = 24.0

var _t: float = 0.0
var _dir: Vector3 = Vector3.FORWARD


func enter(msg: Dictionary[StringName, Variant] = {}) -> void:
	_t = DASH_DUR
	var p: Pawn = actor as Pawn
	if p == null:
		return
	var raw_d: Variant = msg.get(&"dir", Vector3.ZERO)
	if raw_d is Vector3 and not (raw_d as Vector3).is_zero_approx():
		_dir = (raw_d as Vector3).normalized()
	elif p.visual != null:
		_dir = -p.visual.global_transform.basis.z.normalized()
	else:
		_dir = -p.global_transform.basis.z.normalized()

	if p.attrs != null:
		p.attrs.add_tag(&"State.Invuln")
	if AOIApp.audio != null:
		AOIApp.audio.play_sfx_3d_id(&"dash", p.global_position)


func exit() -> void:
	var p: Pawn = actor as Pawn
	if p != null and p.attrs != null:
		p.attrs.remove_tag(&"State.Invuln")


func physics_update(delta: float) -> void:
	var p: Pawn = actor as Pawn
	if p == null:
		return
	_t -= delta
	p.velocity = Vector3(_dir.x * DASH_SPEED, 0.0, _dir.z * DASH_SPEED)
	p.rotate_visual_toward(_dir, delta)
	var _hit: bool = p.move_and_slide()
	if _t <= 0.0:
		if p.is_flying():
			fsm.go_to(&"Flight")
		elif p.is_on_floor():
			fsm.go_to(&"Move")
		else:
			fsm.go_to(&"Air")
```

--- START OF FILE _AOIVerse/game/pawn/states/state_flight.gd ---
```gdscript
class_name StateFlight
extends State
## Celestial SwordFlight locomotion with 3D omnidirectional thrust, banking, and stamina drain.


func enter(_msg: Dictionary[StringName, Variant] = {}) -> void:
	var p: Pawn = actor as Pawn
	if p == null:
		return
	p.set_flying(true)
	if p.velocity.y < 3.5:
		p.velocity.y = 4.5
	if AOIApp.audio != null:
		AOIApp.audio.play_sfx_3d_id(&"skill", p.global_position, 0.05, -6.0)


func exit() -> void:
	var p: Pawn = actor as Pawn
	if p != null:
		p.set_flying(false)
		if p.visual != null:
			p.visual.rotation.z = 0.0


func physics_update(delta: float) -> void:
	var p: Pawn = actor as Pawn
	if p == null:
		return
	if p.attrs != null and not p.attrs.use_stam(8.5 * delta):
		fsm.go_to(&"Air")
		return

	var move_dir: Vector3 = p.get_flight_move_dir()
	var spd: float = p.flight_speed
	if not move_dir.is_zero_approx():
		p.velocity = p.velocity.lerp(move_dir * spd, clampf(delta * 7.5, 0.0, 1.0))
		p.rotate_visual_toward(move_dir, delta)
	else:
		p.velocity = p.velocity.lerp(Vector3(0.0, sin(Time.get_ticks_msec() * 0.004) * 0.45, 0.0), clampf(delta * 5.0, 0.0, 1.0))

	if p.visual != null:
		var bank: float = clampf(-p._intent.x * 0.35, -0.45, 0.45)
		p.visual.rotation.z = lerpf(p.visual.rotation.z, bank, clampf(delta * 8.0, 0.0, 1.0))

	var _hit: bool = p.move_and_slide()
```

--- START OF FILE _AOIVerse/game/pawn/states/state_dead.gd ---
```gdscript
class_name StateDead
extends State
## Terminal incapacitated state freezing motion and firing intent.


func enter(_msg: Dictionary[StringName, Variant] = {}) -> void:
	var p: Pawn = actor as Pawn
	if p == null:
		return
	p.set_firing_held(false)
	p.set_flying(false)
	p.velocity = Vector3.ZERO
	if p.visual != null:
		var tw: Tween = p.visual.create_tween()
		var _p: PropertyTweener = tw.tween_property(p.visual, "scale", Vector3(1.0, 0.12, 1.0), 0.25)


func physics_update(delta: float) -> void:
	var p: Pawn = actor as Pawn
	if p == null:
		return
	if not p.is_on_floor():
		p.velocity.y -= 24.0 * delta
		var _hit: bool = p.move_and_slide()
```

--- START OF FILE _AOIVerse/game/combat/weapon.gd ---
```gdscript
class_name Weapon
extends Node3D
## Modular Weapon actor driven by WeaponData with cancellable reload state.

signal ammo_changed(cur: int, reserve: int)
signal reload_started(duration: float)
signal reloaded
signal fired

@export var data: WeaponData = null
@export var muzzle: Marker3D = null

var ammo: int = 0
var reserve: int = 160
var reloading: bool = false
var _cd: float = 0.0
var _reload_t: float = 0.0


func _ready() -> void:
	if data != null:
		ammo = data.mag_size
		ammo_changed.emit(ammo, reserve)


func _process(delta: float) -> void:
	if _cd > 0.0:
		_cd = maxf(0.0, _cd - delta)
	if reloading:
		_reload_t -= delta
		if _reload_t <= 0.0:
			_finish_reload()


func set_weapon_data(w_data: WeaponData) -> void:
	data = w_data
	reloading = false
	_reload_t = 0.0
	_cd = 0.0
	if data != null:
		ammo = data.mag_size
		reserve = data.mag_size * 5
		ammo_changed.emit(ammo, reserve)


func try_fire() -> bool:
	if data == null or reloading or _cd > 0.0:
		return false
	if ammo <= 0:
		reload()
		return false
	ammo -= 1
	_cd = 60.0 / maxf(1.0, data.rpm)
	ammo_changed.emit(ammo, reserve)
	fired.emit()
	return true


func reload() -> void:
	if data == null or reloading or reserve <= 0 or ammo >= data.mag_size:
		return
	reloading = true
	_reload_t = maxf(0.2, data.reload_sec)
	reload_started.emit(_reload_t)
	if AOIApp.audio != null:
		AOIApp.audio.play_sfx_3d_id(&"reload", global_position)


func _finish_reload() -> void:
	reloading = false
	if data == null:
		return
	var need: int = data.mag_size - ammo
	var load_cnt: int = mini(need, reserve)
	ammo += load_cnt
	reserve -= load_cnt
	ammo_changed.emit(ammo, reserve)
	reloaded.emit()
```

--- START OF FILE _AOIVerse/game/controller/player_ctrl.gd ---
```gdscript
class_name PlayerCtrl
extends BaseCtrl
## Hybrid Mobile + Desktop + Gamepad PlayerCtrl with dedicated look touch-index locking and auto mouse capture.

signal pause_requested

var _stick: Vector2 = Vector2.ZERO
var _look_touch_idx: int = -1
var _touch_fire_held: bool = false


func _ready() -> void:
	if not OS.has_feature("mobile") and DisplayServer.is_touchscreen_available() == false:
		Input.set_mouse_mode(Input.MOUSE_MODE_CAPTURED)


func _exit_tree() -> void:
	Input.set_mouse_mode(Input.MOUSE_MODE_VISIBLE)


func set_stick(dir: Vector2) -> void:
	_stick = dir.limit_length(1.0)


func trigger_jump() -> void:
	if pawn != null:
		pawn.jump()


func trigger_dash() -> void:
	if pawn != null:
		pawn.trigger_dash()


func set_touch_fire(held: bool) -> void:
	_touch_fire_held = held
	if pawn != null:
		pawn.set_firing_held(held)


func trigger_reload() -> void:
	if pawn != null:
		pawn.reload_weapon()


func trigger_flight() -> void:
	if pawn != null:
		pawn.toggle_flight()


func trigger_skill() -> void:
	if pawn != null:
		pawn.trigger_skill_volley()


func trigger_melee() -> void:
	if pawn != null:
		pawn.trigger_melee_slash()


func _unhandled_input(event: InputEvent) -> void:
	if event.is_action_pressed("pause"):
		pause_requested.emit()
		get_viewport().set_input_as_handled()
		return

	if pawn == null:
		return
	if AOIApp.ui != null and AOIApp.ui.has_modal():
		return

	if event is InputEventScreenTouch:
		var touch: InputEventScreenTouch = event as InputEventScreenTouch
		if touch.pressed and _look_touch_idx == -1:
			_look_touch_idx = touch.index
		elif not touch.pressed and touch.index == _look_touch_idx:
			_look_touch_idx = -1
	elif event is InputEventScreenDrag:
		var drag: InputEventScreenDrag = event as InputEventScreenDrag
		if drag.index == _look_touch_idx:
			pawn.look_delta(drag.relative)
	elif event is InputEventMouseButton:
		var mb: InputEventMouseButton = event as InputEventMouseButton
		if mb.pressed and mb.button_index == MOUSE_BUTTON_LEFT:
			if Input.get_mouse_mode() != Input.MOUSE_MODE_CAPTURED and not DisplayServer.is_touchscreen_available():
				Input.set_mouse_mode(Input.MOUSE_MODE_CAPTURED)
				get_viewport().set_input_as_handled()
				return
		if event.is_action("fire"):
			pawn.set_firing_held(mb.pressed)
		elif event.is_action("aim"):
			pawn.set_aiming(mb.pressed)
	elif event is InputEventMouseMotion:
		if Input.get_mouse_mode() == Input.MOUSE_MODE_CAPTURED:
			var motion: InputEventMouseMotion = event as InputEventMouseMotion
			pawn.look_delta(motion.relative)
	elif event.is_action_pressed("jump"):
		pawn.jump()
	elif event.is_action_pressed("dash"):
		pawn.trigger_dash()
	elif event.is_action_pressed("reload"):
		pawn.reload_weapon()
	elif event.is_action_pressed("flight"):
		pawn.toggle_flight()
	elif event.is_action_pressed("skill_1"):
		pawn.trigger_skill_volley()
	elif event.is_action_pressed("melee"):
		pawn.trigger_melee_slash()


func _physics_process(_delta: float) -> void:
	if pawn == null:
		return
	if AOIApp.ui != null and AOIApp.ui.has_modal():
		pawn.set_intent(Vector2.ZERO)
		pawn.set_firing_held(false)
		return

	var move_dir: Vector2 = _stick
	if move_dir.is_zero_approx():
		move_dir = Input.get_vector("move_left", "move_right", "move_forward", "move_backward")
	pawn.set_intent(move_dir)
	pawn.set_sprinting(Input.is_action_pressed("sprint"))
	if Input.is_action_pressed("fire") or _touch_fire_held:
		pawn.set_firing_held(true)
	elif not Input.is_action_pressed("fire"):
		pawn.set_firing_held(false)

	var look_axis: Vector2 = Vector2(
		Input.get_joy_axis(0, JOY_AXIS_RIGHT_X),
		Input.get_joy_axis(0, JOY_AXIS_RIGHT_Y)
	)
	if look_axis.length() > 0.18:
		pawn.look_delta(look_axis * 16.0)
```

--- START OF FILE _AOIVerse/game/controller/ai_ctrl.gd ---
```gdscript
class_name AICtrl
extends BaseCtrl
## World-space AI Controller with strafe orbit, ranged fire cadence, and lunge slash.

@export var aggro_range: float = 42.0
@export var preferred_range: float = 13.0
@export var fire_interval: float = 1.65

var target: Pawn = null
var _fire_t: float = 0.8
var _strafe_sign: float = 1.0
var _strafe_t: float = 2.0


func set_target(t: Pawn) -> void:
	target = t


func _physics_process(delta: float) -> void:
	if pawn == null or pawn.is_dead() or target == null or not is_instance_valid(target) or target.is_dead():
		if pawn != null:
			pawn.set_world_intent(Vector2.ZERO)
		return

	_strafe_t -= delta
	if _strafe_t <= 0.0:
		_strafe_t = randf_range(1.6, 3.2)
		_strafe_sign = -_strafe_sign

	var delta_pos: Vector3 = target.global_position - pawn.global_position
	var flat_delta: Vector3 = Vector3(delta_pos.x, 0.0, delta_pos.z)
	var dist: float = flat_delta.length()
	var dir_to_tgt: Vector3 = flat_delta.normalized() if dist > 0.01 else Vector3.FORWARD

	pawn.rotate_visual_toward(dir_to_tgt, delta)

	if dist > aggro_range:
		pawn.set_world_intent(Vector2.ZERO)
		return

	if dist > preferred_range:
		pawn.set_world_intent(Vector2(dir_to_tgt.x, dir_to_tgt.z))
	elif dist < preferred_range * 0.55:
		var back: Vector3 = -dir_to_tgt
		pawn.set_world_intent(Vector2(back.x, back.z))
	else:
		var strafe: Vector3 = Vector3(-dir_to_tgt.z, 0.0, dir_to_tgt.x) * _strafe_sign
		pawn.set_world_intent(Vector2(strafe.x, strafe.z) * 0.75)

	_fire_t -= delta
	if _fire_t <= 0.0 and dist <= aggro_range:
		_fire_t = fire_interval * randf_range(0.85, 1.2)
		if dist <= 2.9:
			pawn.trigger_melee_slash()
		elif pawn._world != null and pawn._world.ballistics != null:
			var muzzle: Vector3 = pawn.global_position + Vector3(0.0, 1.35, 0.0) + dir_to_tgt * 0.75
			var aim_pt: Vector3 = target.global_position + Vector3(0.0, 1.1, 0.0)
			var shot_dir: Vector3 = (aim_pt - muzzle).normalized()
			pawn._world.ballistics.spawn(
				muzzle,
				shot_dir,
				42.0,
				22.0,
				2.4,
				pawn,
				pawn._exclude_rids,
				pawn.team,
				0.05,
				1.4,
				Color(1.0, 0.36, 0.32, 1.0),
				2.5
			)
```

--- START OF FILE _AOIVerse/game/vfx/vfx_mgr.gd ---
```gdscript
class_name VfxMgr
extends Node3D
## Pooled 3D impact sparks, crit bursts, and defeat explosions driven by Ballistics & WorldCtx.

const POOL_SIZE: int = 24

var _sparks: Array[GPUParticles3D] = []
var _cursor: int = 0


func _ready() -> void:
	for i: int in POOL_SIZE:
		var gp: GPUParticles3D = _build_spark()
		add_child(gp)
		_sparks.append(gp)


func spawn_impact(pos: Vector3, normal: Vector3, is_crit: bool) -> void:
	if _sparks.is_empty():
		return
	var gp: GPUParticles3D = _sparks[_cursor]
	_cursor = (_cursor + 1) % _sparks.size()
	gp.global_position = pos + normal * 0.04
	gp.scale = Vector3.ONE * (1.7 if is_crit else 1.0)
	gp.restart()
	gp.emitting = true


func spawn_defeat_burst(pos: Vector3) -> void:
	spawn_impact(pos + Vector3(0.0, 1.0, 0.0), Vector3.UP, true)
	if AOIApp.audio != null:
		AOIApp.audio.play_sfx_3d_id(&"defeat", pos)


func _build_spark() -> GPUParticles3D:
	var gp: GPUParticles3D = GPUParticles3D.new()
	gp.amount = 14
	gp.lifetime = 0.32
	gp.one_shot = true
	gp.explosiveness = 1.0
	gp.emitting = false

	var pm: ParticleProcessMaterial = ParticleProcessMaterial.new()
	pm.direction = Vector3(0.0, 1.0, 0.0)
	pm.spread = 75.0
	pm.initial_velocity_min = 4.5
	pm.initial_velocity_max = 11.0
	pm.gravity = Vector3(0.0, -16.0, 0.0)
	pm.scale_min = 0.5
	pm.scale_max = 1.2
	gp.process_material = pm

	var mat: StandardMaterial3D = StandardMaterial3D.new()
	mat.shading_mode = BaseMaterial3D.SHADING_MODE_UNSHADED
	mat.blend_mode = BaseMaterial3D.BLEND_MODE_ADD
	mat.albedo_color = Color(1.0, 0.82, 0.38, 1.0)

	var mesh: BoxMesh = BoxMesh.new()
	mesh.size = Vector3(0.09, 0.09, 0.09)
	mesh.material = mat
	gp.draw_pass_1 = mesh
	return gp
```

--- START OF FILE _AOIVerse/game/vfx/dmg_numbers.gd ---
```gdscript
class_name DamageNumbers
extends Control
## Pooled floating world-to-screen damage numbers over MatchUI.

const POOL_SIZE: int = 36

class Entry extends RefCounted:
	var lbl: Label = null
	var world_pos: Vector3 = Vector3.ZERO
	var vel: Vector2 = Vector2.ZERO
	var age: float = 0.0
	var max_age: float = 0.72
	var active: bool = false

var _entries: Array[Entry] = []
var _cursor: int = 0


func _ready() -> void:
	mouse_filter = Control.MOUSE_FILTER_IGNORE
	set_anchors_preset(Control.PRESET_FULL_RECT)
	for i: int in POOL_SIZE:
		var lbl: Label = Label.new()
		lbl.visible = false
		lbl.mouse_filter = Control.MOUSE_FILTER_IGNORE
		lbl.add_theme_font_size_override("font_size", 24)
		add_child(lbl)
		var e: Entry = Entry.new()
		e.lbl = lbl
		_entries.append(e)


func spawn_number(world_pos: Vector3, amount: float, is_crit: bool) -> void:
	if _entries.is_empty():
		return
	var e: Entry = _entries[_cursor]
	_cursor = (_cursor + 1) % _entries.size()
	e.world_pos = world_pos + Vector3(randf_range(-0.35, 0.35), 1.35, randf_range(-0.35, 0.35))
	e.vel = Vector2(randf_range(-28.0, 28.0), -85.0)
	e.age = 0.0
	e.max_age = 0.85 if is_crit else 0.65
	e.active = true

	e.lbl.text = "%d!" % int(roundf(amount)) if is_crit else "%d" % int(roundf(amount))
	e.lbl.add_theme_font_size_override("font_size", 32 if is_crit else 22)
	e.lbl.add_theme_color_override("font_color", Color(1.0, 0.82, 0.25, 1.0) if is_crit else Color(0.95, 0.98, 1.0, 1.0))
	e.lbl.visible = true
	e.lbl.modulate.a = 1.0
	_update_entry_pos(e, 0.0)


func _process(delta: float) -> void:
	var cam: Camera3D = get_viewport().get_camera_3d()
	if cam == null:
		return
	for e: Entry in _entries:
		if not e.active:
			continue
		e.age += delta
		if e.age >= e.max_age:
			e.active = false
			e.lbl.visible = false
			continue
		_update_entry_pos(e, delta, cam)


func _update_entry_pos(e: Entry, _delta: float, cam: Camera3D = null) -> void:
	if cam == null:
		cam = get_viewport().get_camera_3d()
	if cam == null or cam.is_position_behind(e.world_pos):
		e.lbl.visible = false
		return
	var screen_pt: Vector2 = cam.unproject_position(e.world_pos)
	var rise: Vector2 = e.vel * e.age
	e.lbl.visible = true
	e.lbl.position = screen_pt + rise - Vector2(20.0, 16.0)
	var fade_start: float = e.max_age * 0.55
	if e.age > fade_start:
		e.lbl.modulate.a = clampf(1.0 - (e.age - fade_start) / (e.max_age - fade_start), 0.0, 1.0)
```

--- START OF FILE _AOIVerse/game/world/sanctum_builder.gd ---
```gdscript
class_name SanctumBuilder
extends Node3D
## Procedural Xianxia Celestial Sanctum generator leveraging terrain, triplanar, water, foliage, matcap & energy shaders.


func _ready() -> void:
	_build_terrain()
	_build_jade_lake()
	_build_sanctum_plaza()
	_build_floating_spires()
	_build_sky_beacon()
	_build_foliage()


func _build_terrain() -> void:
	var st: SurfaceTool = SurfaceTool.new()
	st.begin(Mesh.PRIMITIVE_TRIANGLES)

	var grid: int = 36
	var span: float = 160.0
	var half: float = span * 0.5
	var step_sz: float = span / float(grid)

	var heights: PackedFloat32Array = PackedFloat32Array()
	heights.resize((grid + 1) * (grid + 1))

	for gz: int in grid + 1:
		for gx: int in grid + 1:
			var wx: float = -half + float(gx) * step_sz
			var wz: float = -half + float(gz) * step_sz
			var dist_center: float = Vector2(wx, wz).length()
			var h: float = 0.0
			if dist_center > 26.0:
				var rim: float = (dist_center - 26.0) * 0.14
				h = sin(wx * 0.08) * cos(wz * 0.08) * 3.8 + rim * clampf((dist_center - 26.0) / 36.0, 0.0, 1.4)
			elif wz > 8.0 and wz < 22.0 and absf(wx) < 12.0:
				h = -1.25
			heights[gz * (grid + 1) + gx] = h

	for gz: int in grid:
		for gx: int in grid:
			var i00: int = gz * (grid + 1) + gx
			var i10: int = i00 + 1
			var i01: int = i00 + (grid + 1)
			var i11: int = i01 + 1

			var p00: Vector3 = Vector3(-half + float(gx) * step_sz, heights[i00], -half + float(gz) * step_sz)
			var p10: Vector3 = Vector3(-half + float(gx + 1) * step_sz, heights[i10], -half + float(gz) * step_sz)
			var p01: Vector3 = Vector3(-half + float(gx) * step_sz, heights[i01], -half + float(gz + 1) * step_sz)
			var p11: Vector3 = Vector3(-half + float(gx + 1) * step_sz, heights[i11], -half + float(gz + 1) * step_sz)

			var uv00: Vector2 = Vector2(float(gx) / float(grid), float(gz) / float(grid))
			var uv10: Vector2 = Vector2(float(gx + 1) / float(grid), float(gz) / float(grid))
			var uv01: Vector2 = Vector2(float(gx) / float(grid), float(gz + 1) / float(grid))
			var uv11: Vector2 = Vector2(float(gx + 1) / float(grid), float(gz + 1) / float(grid))

			_emit_tri(st, p00, p10, p11, uv00, uv10, uv11)
			_emit_tri(st, p00, p11, p01, uv00, uv11, uv01)

	st.generate_normals()
	var arr_mesh: ArrayMesh = st.commit()

	var shd: Shader = ResourceLoader.load("res://assets/shaders/terrain.gdshader") as Shader
	if shd != null:
		var mat: ShaderMaterial = ShaderMaterial.new()
		mat.shader = shd
		mat.set_shader_parameter(&"uv_tiling", 22.0)
		arr_mesh.surface_set_material(0, mat)

	var body: StaticBody3D = StaticBody3D.new()
	body.name = "SanctumTerrain"
	body.collision_layer = 1
	body.collision_mask = 0
	add_child(body)

	var mi: MeshInstance3D = MeshInstance3D.new()
	mi.mesh = arr_mesh
	body.add_child(mi)

	var col: CollisionShape3D = CollisionShape3D.new()
	col.shape = arr_mesh.create_trimesh_shape()
	body.add_child(col)


func _emit_tri(
	st: SurfaceTool,
	a: Vector3,
	b: Vector3,
	c: Vector3,
	uva: Vector2,
	uvb: Vector2,
	uvc: Vector2
) -> void:
	st.set_color(Color(0.1, 0.85, 0.1, 1.0))
	st.set_uv(uva)
	st.add_vertex(a)
	st.set_uv(uvb)
	st.add_vertex(b)
	st.set_uv(uvc)
	st.add_vertex(c)


func _build_jade_lake() -> void:
	var shd: Shader = ResourceLoader.load("res://assets/shaders/water.gdshader") as Shader
	if shd == null:
		return
	var mat: ShaderMaterial = ShaderMaterial.new()
	mat.shader = shd

	var plane: PlaneMesh = PlaneMesh.new()
	plane.size = Vector2(26.0, 16.0)
	plane.subdivide_width = 24
	plane.subdivide_depth = 16
	plane.material = mat

	var mi: MeshInstance3D = MeshInstance3D.new()
	mi.name = "JadeLake"
	mi.mesh = plane
	mi.position = Vector3(0.0, -0.35, 15.0)
	add_child(mi)


func _build_sanctum_plaza() -> void:
	var tri_shd: Shader = ResourceLoader.load("res://assets/shaders/triplanar.gdshader") as Shader
	var stone_mat: ShaderMaterial = null
	if tri_shd != null:
		stone_mat = ShaderMaterial.new()
		stone_mat.shader = tri_shd

	var matcap_shd: Shader = ResourceLoader.load("res://assets/shaders/matcap.gdshader") as Shader
	var gold_mat: ShaderMaterial = null
	if matcap_shd != null:
		gold_mat = ShaderMaterial.new()
		gold_mat.shader = matcap_shd
		gold_mat.set_shader_parameter(&"tint_color", Color(0.95, 0.82, 0.48, 1.0))
		gold_mat.set_shader_parameter(&"metallic_boost", 1.35)

	var ring_angles: int = 8
	for i: int in ring_angles:
		var ang: float = float(i) * TAU / float(ring_angles)
		var pos: Vector3 = Vector3(cos(ang) * 23.0, 4.5, sin(ang) * 23.0)
		_add_static_box(
			"Pillar_%d" % i,
			pos,
			Vector3(1.8, 9.0, 1.8),
			stone_mat
		)
		_add_static_box(
			"PillarCap_%d" % i,
			pos + Vector3(0.0, 4.7, 0.0),
			Vector3(2.4, 0.65, 2.4),
			gold_mat
		)

	_add_static_box("CoverLeft", Vector3(-8.5, 1.1, -6.0), Vector3(3.4, 2.2, 1.2), stone_mat)
	_add_static_box("CoverRight", Vector3(8.5, 1.1, -6.0), Vector3(3.4, 2.2, 1.2), stone_mat)
	_add_static_box("AltarBridge", Vector3(0.0, 0.15, 7.2), Vector3(4.5, 0.35, 5.2), stone_mat)


func _build_floating_spires() -> void:
	var tri_shd: Shader = ResourceLoader.load("res://assets/shaders/triplanar.gdshader") as Shader
	var spire_mat: ShaderMaterial = null
	if tri_shd != null:
		spire_mat = ShaderMaterial.new()
		spire_mat.shader = tri_shd
		spire_mat.set_shader_parameter(&"tint_wall", Color(0.36, 0.38, 0.46, 1.0))

	var spire_positions: Array[Vector3] = [
		Vector3(-28.0, 16.0, -34.0),
		Vector3(0.0, 22.0, -46.0),
		Vector3(30.0, 18.0, -32.0),
		Vector3(-16.0, 11.0, -24.0),
		Vector3(16.0, 12.0, -24.0),
	]
	var spire_sizes: Array[Vector3] = [
		Vector3(6.0, 16.0, 6.0),
		Vector3(10.0, 24.0, 10.0),
		Vector3(7.0, 18.0, 7.0),
		Vector3(4.5, 4.5, 4.5),
		Vector3(4.5, 4.5, 4.5),
	]
	for idx: int in spire_positions.size():
		_add_static_box(
			"FloatingSpire_%d" % idx,
			spire_positions[idx],
			spire_sizes[idx],
			spire_mat
		)


func _build_sky_beacon() -> void:
	var e_shd: Shader = ResourceLoader.load("res://assets/shaders/energy.gdshader") as Shader
	if e_shd == null:
		return
	var mat: ShaderMaterial = ShaderMaterial.new()
	mat.shader = e_shd
	mat.set_shader_parameter(&"core_color", Color(0.86, 0.96, 1.0, 1.0))
	mat.set_shader_parameter(&"edge_color", Color(0.35, 0.72, 1.0, 0.85))
	mat.set_shader_parameter(&"intensity", 2.4)

	var cyl: CylinderMesh = CylinderMesh.new()
	cyl.top_radius = 0.65
	cyl.bottom_radius = 1.4
	cyl.height = 95.0
	cyl.material = mat

	var mi: MeshInstance3D = MeshInstance3D.new()
	mi.name = "CelestialBeacon"
	mi.mesh = cyl
	mi.position = Vector3(0.0, 48.0, -46.0)
	mi.cast_shadow = GeometryInstance3D.SHADOW_CASTING_SETTING_OFF
	add_child(mi)


func _build_foliage() -> void:
	var f_shd: Shader = ResourceLoader.load("res://assets/shaders/foliage.gdshader") as Shader
	if f_shd == null:
		return
	var mat: ShaderMaterial = ShaderMaterial.new()
	mat.shader = f_shd

	var blade: QuadMesh = QuadMesh.new()
	blade.size = Vector2(0.75, 1.2)
	blade.center_offset = Vector3(0.0, 0.6, 0.0)
	blade.material = mat

	var count: int = 180
	var mm: MultiMesh = MultiMesh.new()
	mm.transform_format = MultiMesh.TRANSFORM_3D
	mm.mesh = blade
	mm.instance_count = count

	for i: int in count:
		var ang: float = randf_range(0.0, TAU)
		var rad: float = randf_range(12.0, 32.0)
		var x: float = cos(ang) * rad
		var z: float = sin(ang) * rad
		var b: Basis = Basis.from_euler(Vector3(0.0, randf_range(0.0, TAU), 0.0))
		b = b.scaled(Vector3.ONE * randf_range(0.7, 1.45))
		mm.set_instance_transform(i, Transform3D(b, Vector3(x, 0.0, z)))

	var mmi: MultiMeshInstance3D = MultiMeshInstance3D.new()
	mmi.name = "SanctumGrass"
	mmi.multimesh = mm
	mmi.cast_shadow = GeometryInstance3D.SHADOW_CASTING_SETTING_OFF
	add_child(mmi)


func _add_static_box(node_name: String, pos: Vector3, sz: Vector3, mat: Material) -> void:
	var body: StaticBody3D = StaticBody3D.new()
	body.name = node_name
	body.position = pos
	body.collision_layer = 1
	body.collision_mask = 0
	add_child(body)

	var shape: BoxShape3D = BoxShape3D.new()
	shape.size = sz
	var col: CollisionShape3D = CollisionShape3D.new()
	col.shape = shape
	body.add_child(col)

	var mesh: BoxMesh = BoxMesh.new()
	mesh.size = sz
	if mat != null:
		mesh.material = mat
	var mi: MeshInstance3D = MeshInstance3D.new()
	mi.mesh = mesh
	body.add_child(mi)
```

--- START OF FILE _AOIVerse/game/world/range_target.gd ---
```gdscript
class_name RangeTarget
extends Node3D
## Interactive destructible spirit-target dummy with critical weakspot head and auto-respawn.

@onready var attrs: AttrSet = $AttrSet
@onready var body_hurtbox: Hurtbox3D = $BodyHurtbox
@onready var head_hurtbox: Hurtbox3D = $HeadHurtbox
@onready var visual_root: Node3D = $Visual

var _hit_flash: float = 0.0
var _respawn_t: float = 0.0
var _meshes: Array[MeshInstance3D] = []


func _ready() -> void:
	for c: Node in visual_root.get_children():
		if c is MeshInstance3D:
			_meshes.append(c as MeshInstance3D)

	if body_hurtbox != null:
		body_hurtbox.attrs = attrs
		body_hurtbox.team = 1
		var _e1: int = body_hurtbox.hit_taken.connect(_on_hit)
	if head_hurtbox != null:
		head_hurtbox.attrs = attrs
		head_hurtbox.team = 1
		head_hurtbox.weakspot_mult = 2.0
		var _e2: int = head_hurtbox.hit_taken.connect(_on_hit)
	if attrs != null:
		var _e3: int = attrs.died.connect(_on_died)


func bind_world(ctx: WorldCtx) -> void:
	if body_hurtbox != null:
		body_hurtbox.world_ctx = ctx
	if head_hurtbox != null:
		head_hurtbox.world_ctx = ctx


func _process(delta: float) -> void:
	if _hit_flash > 0.0:
		_hit_flash = maxf(0.0, _hit_flash - delta * 6.5)
		for mi: MeshInstance3D in _meshes:
			mi.set_instance_shader_parameter(&"hit_flash", _hit_flash)

	if _respawn_t > 0.0:
		_respawn_t -= delta
		if _respawn_t <= 0.0:
			_respawn()


func _on_hit(_amt: float, _crit: bool, _src: Node, _spec: DmgSpec) -> void:
	_hit_flash = 1.0
	for mi: MeshInstance3D in _meshes:
		mi.set_instance_shader_parameter(&"hit_flash", 1.0)
	if visual_root != null:
		var tw: Tween = visual_root.create_tween()
		var _p1: PropertyTweener = tw.tween_property(visual_root, "rotation_degrees:x", -14.0, 0.06)
		var _p2: PropertyTweener = tw.tween_property(visual_root, "rotation_degrees:x", 0.0, 0.18)


func _on_died(_killer: Node) -> void:
	_respawn_t = 3.0
	if visual_root != null:
		visual_root.visible = false
	if body_hurtbox != null:
		body_hurtbox.set_deferred("monitorable", false)
	if head_hurtbox != null:
		head_hurtbox.set_deferred("monitorable", false)


func _respawn() -> void:
	if attrs != null:
		attrs.reset_pool()
	if visual_root != null:
		visual_root.visible = true
	if body_hurtbox != null:
		body_hurtbox.monitorable = true
	if head_hurtbox != null:
		head_hurtbox.monitorable = true
```

--- START OF FILE _AOIVerse/game/world/enemy_sentinel.gd ---
```gdscript
class_name EnemySentinel
extends Pawn
## Pooled Sanctum Construct enemy controlled by an AICtrl.

@onready var ai_ctrl: AICtrl = get_node_or_null("AICtrl") as AICtrl

var wave_tier: int = 1


func setup_wave(target_pawn: Pawn, tier: int, ctx: WorldCtx) -> void:
	wave_tier = maxi(1, tier)
	team = 1
	bind_world(ctx)
	if attrs != null:
		attrs.base_hp = 160.0 + float(wave_tier - 1) * 45.0
		attrs.base_def = 15.0 + float(wave_tier - 1) * 5.0
		attrs.reset_pool()
	if visual != null:
		visual.scale = Vector3.ONE
	if ai_ctrl != null:
		ai_ctrl.possess(self)
		ai_ctrl.set_target(target_pawn)


func on_pool_despawn() -> void:
	super.on_pool_despawn()
	if ai_ctrl != null:
		ai_ctrl.set_target(null)
```

--- START OF FILE _AOIVerse/game/loading/loading_ui.gd ---
```gdscript
extends Control
## Loading overlay bound to AOIApp.scene.load_progress.

@onready var _bar: ProgressBar = %ProgressBar
@onready var _label: Label = %ProgressLabel


func _ready() -> void:
	if AOIApp.scene != null:
		var err: int = AOIApp.scene.load_progress.connect(_on_progress)
		if err != OK:
			AOIApp.logger.warn("LoadingUI", "Connect failed (%d)" % err)


func _on_progress(pct: float) -> void:
	var val: float = clampf(pct * 100.0, 0.0, 100.0)
	_bar.value = val
	_label.text = "%s %d%%" % [tr("PHASE_WARMUP"), int(val)]
```

--- START OF FILE _AOIVerse/game/lobby/lobby.gd ---
```gdscript
extends Node
## Lobby world entry mounting LobbyUI via AOIApp.ui.

const LOBBY_UI_SCENE: PackedScene = preload("res://content/ui/lobby_ui.tscn")


func _ready() -> void:
	Input.set_mouse_mode(Input.MOUSE_MODE_VISIBLE)
	var _v: UIView = AOIApp.ui.open_view(LOBBY_UI_SCENE, AOIUI.Layer.BASE)
```

--- START OF FILE _AOIVerse/game/lobby/lobby_ui.gd ---
```gdscript
extends UIView
## AOIVerse Lobby UI screen with Loadout selector, profile stats, and Settings modal.

const RANGE_PATH: String = "res://content/worlds/range.tscn"
const SETTINGS_SCENE: PackedScene = preload("res://content/ui/settings_ui.tscn")

@onready var _title_lbl: Label = %TitleLabel
@onready var _sub_lbl: Label = %SubLabel
@onready var _play_btn: Button = %PlayButton
@onready var _settings_btn: Button = %SettingsButton
@onready var _char_btn: Button = %CharSelectButton
@onready var _wpn_btn: Button = %WeaponSelectButton
@onready var _stats_lbl: Label = %StatsLabel
@onready var _gold_lbl: Label = %GoldLabel

var _char_idx: int = 0
var _wpn_idx: int = 0


func on_open(_params: Dictionary[StringName, Variant] = {}) -> void:
	allow_back_close = false
	var _e1: int = _play_btn.pressed.connect(_on_play)
	var _e2: int = _settings_btn.pressed.connect(_on_settings)
	var _e3: int = _char_btn.pressed.connect(_on_cycle_char)
	var _e4: int = _wpn_btn.pressed.connect(_on_cycle_weapon)
	if AOIApp.locale != null:
		var _e5: int = AOIApp.locale.locale_changed.connect(_on_locale_changed)
	_sync_indices_from_save()
	_refresh_texts()


func on_close() -> void:
	if AOIApp.locale != null and AOIApp.locale.locale_changed.is_connected(_on_locale_changed):
		AOIApp.locale.locale_changed.disconnect(_on_locale_changed)


func _on_locale_changed(_code: String) -> void:
	_refresh_texts()


func _sync_indices_from_save() -> void:
	if AOIApp.save == null:
		return
	var saved_cid: StringName = AOIApp.save.get_char_id()
	var saved_wid: StringName = AOIApp.save.get_weapon_id()
	for i: int in AOIApp.data.char_order.size():
		if AOIApp.data.char_order[i].id == saved_cid:
			_char_idx = i
			break
	for j: int in AOIApp.data.weapon_order.size():
		if AOIApp.data.weapon_order[j].id == saved_wid:
			_wpn_idx = j
			break


func _refresh_texts() -> void:
	_title_lbl.text = tr("GAME_TITLE")
	_sub_lbl.text = tr("GAME_SUBTITLE")
	_play_btn.text = tr("BTN_ENTER_SANCTUM")
	_settings_btn.text = tr("BTN_SETTINGS")

	if not AOIApp.data.char_order.is_empty():
		var c: CharData = AOIApp.data.char_order[_char_idx % AOIApp.data.char_order.size()]
		_char_btn.text = "%s: %s" % [tr("LBL_CHARACTER"), tr(c.name_key)]
	if not AOIApp.data.weapon_order.is_empty():
		var w: WeaponData = AOIApp.data.weapon_order[_wpn_idx % AOIApp.data.weapon_order.size()]
		_wpn_btn.text = "%s: %s" % [tr("LBL_WEAPON"), tr(w.name_key)]

	if AOIApp.save != null:
		var gold: int = AOIApp.save.get_currency("gold")
		var bw: int = AOIApp.save.get_stat_int("best_wave", 0)
		var bs: int = AOIApp.save.get_stat_int("best_score", 0)
		var tk: int = AOIApp.save.get_stat_int("total_kills", 0)
		_gold_lbl.text = "Gold: %d" % gold
		_stats_lbl.text = "%s: %d  |  %s: %d  |  %s: %d" % [
			tr("LBL_BEST_WAVE"), bw,
			tr("LBL_BEST_SCORE"), bs,
			tr("LBL_TOTAL_KILLS"), tk,
		]


func _on_cycle_char() -> void:
	if AOIApp.data.char_order.is_empty():
		return
	_char_idx = (_char_idx + 1) % AOIApp.data.char_order.size()
	var c: CharData = AOIApp.data.char_order[_char_idx]
	if AOIApp.save != null:
		AOIApp.save.set_char_id(c.id)
	if AOIApp.audio != null:
		AOIApp.audio.play_ui(&"ui_click")
	_refresh_texts()


func _on_cycle_weapon() -> void:
	if AOIApp.data.weapon_order.is_empty():
		return
	_wpn_idx = (_wpn_idx + 1) % AOIApp.data.weapon_order.size()
	var w: WeaponData = AOIApp.data.weapon_order[_wpn_idx]
	if AOIApp.save != null:
		AOIApp.save.set_weapon_id(w.id)
	if AOIApp.audio != null:
		AOIApp.audio.play_ui(&"ui_click")
	_refresh_texts()


func _on_settings() -> void:
	if AOIApp.audio != null:
		AOIApp.audio.play_ui(&"ui_click")
	var _v: UIView = AOIApp.ui.open_view(SETTINGS_SCENE, AOIUI.Layer.WINDOW)


func _on_play() -> void:
	if AOIApp.audio != null:
		AOIApp.audio.play_ui(&"ui_click")
	_play_btn.disabled = true
	if AOIApp.save != null:
		AOIApp.save.flush_dirty()
	var _ok: bool = AOIApp.flow.go(AOIFlow.Phase.LOADING)
	AOIApp.scene.go_to(RANGE_PATH)
```

--- START OF FILE _AOIVerse/game/match/match_ui.gd ---
```gdscript
class_name MatchUI
extends UIView
## In-match AAA HUD with SafeArea, Joypad, Weapon/Ammo/Stamina readouts, Crosshair hit-marker, and DamageNumbers.

signal pause_requested
signal trial_requested

@onready var _hp_bar: ProgressBar = %HPBar
@onready var _stam_bar: ProgressBar = %StamBar
@onready var _ammo_lbl: Label = %AmmoLabel
@onready var _wave_lbl: Label = %WaveLabel
@onready var _score_lbl: Label = %ScoreLabel
@onready var _perf_lbl: Label = %PerfLabel
@onready var _phase_lbl: Label = %PhaseLabel
@onready var _pause_btn: Button = %PauseButton
@onready var _trial_btn: Button = %TrialButton
@onready var _joypad: Joypad = %Joypad
@onready var _jump_btn: Button = %JumpButton
@onready var _dash_btn: Button = %DashButton
@onready var _fire_btn: Button = %FireButton
@onready var _reload_btn: Button = %ReloadButton
@onready var _flight_btn: Button = %FlightButton
@onready var _skill_btn: Button = %SkillButton
@onready var _melee_btn: Button = %MeleeButton
@onready var _hit_marker: Control = %HitMarker
@onready var _dmg_layer: DamageNumbers = %DamageNumbers

var _t: float = 0.0
var _hit_t: float = 0.0
var _attrs: AttrSet = null
var _weapon: Weapon = null
var _ctrl: PlayerCtrl = null


func on_open(_params: Dictionary[StringName, Variant] = {}) -> void:
	allow_back_close = false
	var _e1: int = _pause_btn.pressed.connect(func() -> void: pause_requested.emit())
	var _e2: int = _trial_btn.pressed.connect(func() -> void: trial_requested.emit())
	if _hit_marker != null:
		_hit_marker.modulate.a = 0.0
	_refresh_labels()


func on_close() -> void:
	_unbind_pawn_signals()
	_ctrl = null


func bind_pawn(p: Pawn) -> void:
	if p == null:
		return
	_unbind_pawn_signals()

	if p.attrs != null:
		_attrs = p.attrs
		var _eh: int = _attrs.hp_changed.connect(_on_hp)
		var _es: int = _attrs.stam_changed.connect(_on_stam)
		_on_hp(_attrs.hp, _attrs.stat(&"hp"))
		_on_stam(_attrs.stam, _attrs.stat(&"stam"))

	if p.weapon != null:
		_weapon = p.weapon
		var _ea: int = _weapon.ammo_changed.connect(_on_ammo)
		var _er: int = _weapon.reload_started.connect(_on_reload_start)
		var _ed: int = _weapon.reloaded.connect(_on_reloaded)
		_on_ammo(_weapon.ammo, _weapon.reserve)

	var _ef: int = p.flight_toggled.connect(_on_flight_toggled)
	var _esk: int = p.skill_cooldown_changed.connect(_on_skill_cd)


func bind_ctrl(c: PlayerCtrl) -> void:
	_ctrl = c
	if _joypad != null:
		var _ej: int = _joypad.moved.connect(func(d: Vector2) -> void:
			if is_instance_valid(_ctrl):
				_ctrl.set_stick(d)
		)
	if _jump_btn != null:
		var _e1: int = _jump_btn.pressed.connect(func() -> void:
			if is_instance_valid(_ctrl):
				_ctrl.trigger_jump()
		)
	if _dash_btn != null:
		var _e2: int = _dash_btn.pressed.connect(func() -> void:
			if is_instance_valid(_ctrl):
				_ctrl.trigger_dash()
		)
	if _fire_btn != null:
		var _e3: int = _fire_btn.button_down.connect(func() -> void:
			if is_instance_valid(_ctrl):
				_ctrl.set_touch_fire(true)
		)
		var _e4: int = _fire_btn.button_up.connect(func() -> void:
			if is_instance_valid(_ctrl):
				_ctrl.set_touch_fire(false)
		)
	if _reload_btn != null:
		var _e5: int = _reload_btn.pressed.connect(func() -> void:
			if is_instance_valid(_ctrl):
				_ctrl.trigger_reload()
		)
	if _flight_btn != null:
		var _e6: int = _flight_btn.pressed.connect(func() -> void:
			if is_instance_valid(_ctrl):
				_ctrl.trigger_flight()
		)
	if _skill_btn != null:
		var _e7: int = _skill_btn.pressed.connect(func() -> void:
			if is_instance_valid(_ctrl):
				_ctrl.trigger_skill()
		)
	if _melee_btn != null:
		var _e8: int = _melee_btn.pressed.connect(func() -> void:
			if is_instance_valid(_ctrl):
				_ctrl.trigger_melee()
		)


func set_phase_text(txt: String) -> void:
	_phase_lbl.text = txt


func set_wave_score(wave: int, score: int, trial_active: bool) -> void:
	_wave_lbl.text = "%s %d" % [tr("HUD_WAVE"), wave]
	_score_lbl.text = "%s %d" % [tr("HUD_SCORE"), score]
	if _trial_btn != null:
		_trial_btn.visible = not trial_active


func show_damage(world_pos: Vector3, amount: float, is_crit: bool) -> void:
	if _dmg_layer != null:
		_dmg_layer.spawn_number(world_pos, amount, is_crit)
	_hit_t = 1.0
	if _hit_marker != null:
		_hit_marker.modulate = Color(1.0, 0.78, 0.25, 1.0) if is_crit else Color(1.0, 1.0, 1.0, 0.9)


func _process(delta: float) -> void:
	_t += delta
	if _t >= 0.4:
		_t = 0.0
		var s: AOILog.PerfSnap = AOIApp.logger.snap()
		_perf_lbl.text = "%d FPS | %d DC | %d ms" % [s.fps, s.draw_calls, AOIApp.net.ping_ms]

	if _hit_t > 0.0 and _hit_marker != null:
		_hit_t = maxf(0.0, _hit_t - delta * 6.0)
		_hit_marker.modulate.a = _hit_t


func _refresh_labels() -> void:
	if _trial_btn != null:
		_trial_btn.text = tr("BTN_START_TRIAL")
	if _jump_btn != null:
		_jump_btn.text = tr("HUD_JUMP")
	if _dash_btn != null:
		_dash_btn.text = tr("HUD_DASH")
	if _fire_btn != null:
		_fire_btn.text = tr("HUD_FIRE")
	if _reload_btn != null:
		_reload_btn.text = tr("HUD_RELOAD")
	if _flight_btn != null:
		_flight_btn.text = tr("HUD_FLIGHT")
	if _skill_btn != null:
		_skill_btn.text = tr("HUD_SKILL")
	if _melee_btn != null:
		_melee_btn.text = tr("HUD_MELEE")


func _unbind_pawn_signals() -> void:
	if is_instance_valid(_attrs):
		if _attrs.hp_changed.is_connected(_on_hp):
			_attrs.hp_changed.disconnect(_on_hp)
		if _attrs.stam_changed.is_connected(_on_stam):
			_attrs.stam_changed.disconnect(_on_stam)
	if is_instance_valid(_weapon):
		if _weapon.ammo_changed.is_connected(_on_ammo):
			_weapon.ammo_changed.disconnect(_on_ammo)
		if _weapon.reload_started.is_connected(_on_reload_start):
			_weapon.reload_started.disconnect(_on_reload_start)
		if _weapon.reloaded.is_connected(_on_reloaded):
			_weapon.reloaded.disconnect(_on_reloaded)
	_attrs = null
	_weapon = null


func _on_hp(cur: float, max_val: float) -> void:
	_hp_bar.max_value = maxf(1.0, max_val)
	_hp_bar.value = cur


func _on_stam(cur: float, max_val: float) -> void:
	if _stam_bar != null:
		_stam_bar.max_value = maxf(1.0, max_val)
		_stam_bar.value = cur


func _on_ammo(cur: int, reserve: int) -> void:
	if _ammo_lbl != null:
		_ammo_lbl.text = "%d / %d" % [cur, reserve]


func _on_reload_start(_dur: float) -> void:
	if _ammo_lbl != null:
		_ammo_lbl.text = tr("HUD_RELOADING")


func _on_reloaded() -> void:
	if _weapon != null:
		_on_ammo(_weapon.ammo, _weapon.reserve)


func _on_flight_toggled(active: bool) -> void:
	if active and AOIApp.ui != null:
		AOIApp.ui.toast(tr("HUD_FLIGHT_ON"), Color(0.42, 0.92, 1.0, 1.0), 1.4)


func _on_skill_cd(rem: float, _total: float) -> void:
	if _skill_btn == null:
		return
	if rem > 0.05:
		_skill_btn.disabled = true
		_skill_btn.text = "%.1fs" % rem
	else:
		_skill_btn.disabled = false
		_skill_btn.text = tr("HUD_SKILL")
```

--- START OF FILE _AOIVerse/game/match/match_mode.gd ---
```gdscript
class_name MatchMode
extends GameMode
## MatchMode coordinating Sanctum Wave Trials, ObjectPool Enemies, Range Targets, VFX, and Pause/Exit flow.

const LOBBY_PATH: String = "res://content/worlds/lobby.tscn"
const RANGE_PATH: String = "res://content/worlds/range.tscn"
const MATCH_UI_SCENE: PackedScene = preload("res://content/ui/match_ui.tscn")
const PAUSE_UI_SCENE: PackedScene = preload("res://content/ui/pause_ui.tscn")
const ENEMY_SCENE: PackedScene = preload("res://content/prefabs/enemy_sentinel.tscn")
const TARGET_SCENE: PackedScene = preload("res://content/prefabs/range_target.tscn")

@export var player_ctrl: PlayerCtrl = null
@export var actors_root: Node3D = null
@export var vfx_mgr: VfxMgr = null
@export var atmos_rig: AtmosphereRig = null

var _hud: MatchUI = null
var _player: Pawn = null
var _wave: int = 0
var _score: int = 0
var _kills: int = 0
var _alive_enemies: int = 0
var _trial_active: bool = false
var _next_wave_t: float = 0.0


func _on_mode_ready() -> void:
	if player_ctrl == null:
		player_ctrl = get_parent().get_node_or_null("PlayerCtrl") as PlayerCtrl
	if actors_root == null:
		actors_root = get_tree().current_scene.get_node_or_null("Actors") as Node3D

	var _ok: bool = AOIApp.flow.go(AOIFlow.Phase.MATCH)
	var _ep: int = phase_changed.connect(_on_phase)
	if player_ctrl != null:
		var _epause: int = player_ctrl.pause_requested.connect(_open_pause_menu)

	_player = spawn_player(player_ctrl, actors_root)
	_apply_saved_loadout(_player)
	_spawn_range_targets()

	if world_ctx != null:
		if world_ctx.pool != null:
			world_ctx.pool.prewarm(&"enemy_sentinel", EN
