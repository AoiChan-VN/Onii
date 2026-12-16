Dưới đây là bản thiết kế và mã nguồn hoàn chỉnh được xây dựng lại từ đầu cho **AOIVerse** (thể loại **Tu Tiên Anime Action RPG — Stylize Siêu Thực**, chặt chém combo liên hoàn, Ngự Kiếm Phi Hành, Vạn Kiếm Quy Tông, Thiên Kiếm Giáng Lâm, Perfect Dodge, Hitstop, kết hợp đầy đủ 14 màn hình + Settings + HUD Customization chuẩn tài liệu `UI_UX_DOCUMENTATION_PACKAGE` trên **Godot 4.8-stable · GL Compatibility · Jolt Physics · Android Sensor Landscape**).

### Các file giữ nguyên — Copy trực tiếp từ dự án cũ `_AOIVerse` sang dự án mới
- `res://icon.png` và `res://icon.png.import`
- `res://content/audio/bus_layout.tres`
- `res://data/locale/locales.cfg`
- `res://assets/shaders/blob_shadow.gdshader`
- `res://assets/shaders/foliage.gdshader`
- `res://assets/shaders/matcap.gdshader`
- `res://assets/shaders/sky.gdshader`
- `res://assets/shaders/terrain.gdshader`
- `res://assets/shaders/triplanar.gdshader`
- `res://assets/shaders/water.gdshader`
- `res://aoi/core/service.gd`
- `res://aoi/core/registry.gd`
- `res://aoi/core/jobs.gd`
- `res://aoi/gameplay/dmg_spec.gd`
- `res://aoi/gameplay/state.gd`
- `res://aoi/gameplay/fsm.gd`
- `res://aoi/gameplay/ctrl.gd`

*(Các file cũ như `wpn_sprit_repeater.tres`, `teticle_hud.gd`, `toon.gdshader`, `net.gd`, `lobby_ui.tscn`, `lobby_ui.gd` đã được dọn bỏ hoặc thay thế hoàn toàn bên dưới.)*

**res://project.godot**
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
config/version="0.3.0"
run/main_scene="res://boot/boot.tscn"
config/quit_on_go_back=false
config/features=PackedStringArray("4.8", "GL Compatibility")
boot_splash/bg_color=Color(0.0392157, 0.0470588, 0.0666667, 1)
config/icon="res://icon.png"
boot_splash/image="res://icon.png"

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
window/handheld/orientation=6

[gui]

theme/custom="res://content/ui/theme.tres"

[input]

move_forward={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":87,"key_label":0,"unicode":119,"location":0,"echo":false,"script":null)]
}
move_backward={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":83,"key_label":0,"unicode":115,"location":0,"echo":false,"script":null)]
}
move_left={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":65,"key_label":0,"unicode":97,"location":0,"echo":false,"script":null)]
}
move_right={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":68,"key_label":0,"unicode":100,"location":0,"echo":false,"script":null)]
}
jump={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":32,"key_label":0,"unicode":32,"location":0,"echo":false,"script":null)]
}
sprint={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":4194325,"key_label":0,"unicode":0,"location":0,"echo":false,"script":null)]
}
dash={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":81,"key_label":0,"unicode":113,"location":0,"echo":false,"script":null)]
}
flight={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":70,"key_label":0,"unicode":102,"location":0,"echo":false,"script":null)]
}
skill_1={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":69,"key_label":0,"unicode":101,"location":0,"echo":false,"script":null)]
}
ultimate={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":82,"key_label":0,"unicode":114,"location":0,"echo":false,"script":null)]
}
attack={
"deadzone": 0.2,
"events": [Object(InputEventMouseButton,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"button_mask":1,"position":Vector2(0, 0),"global_position":Vector2(0, 0),"factor":1.0,"button_index":1,"canceled":false,"pressed":true,"double_click":false,"script":null)]
}
heavy_attack={
"deadzone": 0.2,
"events": [Object(InputEventMouseButton,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"button_mask":2,"position":Vector2(0, 0),"global_position":Vector2(0, 0),"factor":1.0,"button_index":2,"canceled":false,"pressed":true,"double_click":false,"script":null)]
}
interact={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":71,"key_label":0,"unicode":103,"location":0,"echo":false,"script":null)]
}
lock_target={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":4194306,"key_label":0,"unicode":0,"location":0,"echo":false,"script":null)]
}
weapon_slot_1={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":49,"key_label":0,"unicode":49,"location":0,"echo":false,"script":null)]
}
weapon_slot_2={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":50,"key_label":0,"unicode":50,"location":0,"echo":false,"script":null)]
}
pause={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":4194305,"key_label":0,"unicode":0,"location":0,"echo":false,"script":null)]
}

[input_devices]

joypads/ignore_joypad_on_unfocused_application=true
pointing/emulate_touch_from_mouse=true

[layer_names]

3d_render/layer_1="World_Geometry"
3d_render/layer_2="Actors_Dynamic"
3d_physics/layer_1="World_Static"
3d_physics/layer_2="Pawn_Player"
3d_physics/layer_3="Pawn_Enemy"
3d_physics/layer_4="Combat_Hitbox"
3d_physics/layer_5="Combat_Hurtbox"
3d_physics/layer_6="Projectile"
3d_physics/layer_7="Interactable"
3d_physics/layer_8="Trigger_Volume"

[physics]

common/max_physics_steps_per_frame=4
3d/physics_engine="Jolt Physics"
3d/default_gravity=24.0

[rendering]

renderer/rendering_method="gl_compatibility"
renderer/rendering_method.mobile="gl_compatibility"
textures/vram_compression/import_etc2_astc=true
environment/defaults/default_environment="res://content/env/default_env.tres"

[shader_globals]

global_sun_dir={
"type": "vec3",
"value": Vector3(-0.48, -0.52, -0.7)
}
global_sun_color={
"type": "color",
"value": Color(1, 0.88, 0.72, 1)
}
global_fog_color={
"type": "color",
"value": Color(0.76, 0.62, 0.64, 1)
}
global_wind_data={
"type": "vec4",
"value": Vector4(0.86, 0.51, 0.75, 1.55)
}
global_weather_data={
"type": "vec4",
"value": Vector4(0, 0, 0, 0)
}
```

**res://export_presets.cfg**
```ini
[preset.0]

name="Android_Prod"
platform="Android"
runnable=true
advanced_options=true
dedicated_server=false
custom_features="production,mobile"
export_filter="all_resources"
include_filter=""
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
package/signed=true
permissions/internet=false
permissions/access_network_state=false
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
include_filter=""
exclude_filter="raw_assets/*,builds/*"
export_path="builds/android/AOIVerse_dev.apk"
encrypt_pck=false
encrypt_directory=false

[preset.1.options]

architectures/armeabi-v7a=false
architectures/arm64-v8a=true
gradle_build/use_gradle_build=false
gradle_build/export_format=0
gradle_build/min_sdk="24"
gradle_build/target_sdk="35"
package/unique_name="com.aoiverse.game.dev"
package/name="AOIVerse Dev"
permissions/internet=false
permissions/access_network_state=false
screen/immersive_mode=true
screen/support_small=true
screen/support_normal=true
screen/support_large=true
screen/support_xlarge=true
xr_features/xr_mode=0
```

**res://assets/shaders/anime_toon.gdshader**
```glsl
shader_type spatial;
render_mode unshaded, cull_back;

global uniform mediump vec3 global_sun_dir;
global uniform lowp vec4 global_sun_color;
global uniform lowp vec4 global_fog_color;
global uniform lowp vec4 global_weather_data;

group_uniforms AnimeSurface;
uniform sampler2D albedo_tex : source_color, filter_linear_mipmap, hint_default_white;
uniform lowp vec4 tint_color : source_color = vec4(1.0, 1.0, 1.0, 1.0);
uniform lowp vec4 shadow_tint : source_color = vec4(0.42, 0.48, 0.72, 1.0);
uniform lowp vec4 sss_color : source_color = vec4(0.98, 0.48, 0.36, 1.0);
uniform lowp float sss_strength : hint_range(0.0, 1.0) = 0.28;

group_uniforms AnimeLighting;
uniform lowp float cel_threshold_a : hint_range(-0.4, 0.6) = 0.08;
uniform lowp float cel_threshold_b : hint_range(0.1, 0.9) = 0.52;
uniform lowp vec4 rim_color : source_color = vec4(0.76, 0.94, 1.0, 1.0);
uniform lowp float rim_power : hint_range(1.0, 6.0) = 2.6;
uniform lowp float rim_strength : hint_range(0.0, 1.5) = 0.68;
uniform lowp float spec_strength : hint_range(0.0, 1.2) = 0.42;

group_uniforms Fog;
uniform highp float fog_start : hint_range(15.0, 160.0) = 60.0;
uniform highp float fog_end : hint_range(50.0, 260.0) = 175.0;

instance uniform lowp float hit_flash : hint_range(0.0, 1.0) = 0.0;
instance uniform lowp float telegraph_glow : hint_range(0.0, 1.0) = 0.0;

varying lowp vec2 v_uv;
varying mediump vec3 v_world_normal;
varying highp vec3 v_world_pos;

void vertex() {
	v_world_pos = (MODEL_MATRIX * vec4(VERTEX, 1.0)).xyz;
	v_uv = UV;
	v_world_normal = normalize((MODEL_MATRIX * vec4(NORMAL, 0.0)).xyz);
}

void fragment() {
	lowp vec3 base_tex = texture(albedo_tex, v_uv).rgb * tint_color.rgb;
	mediump vec3 n = normalize(v_world_normal);
	mediump vec3 to_cam = CAMERA_POSITION_WORLD - v_world_pos;
	highp float cam_dist = length(to_cam);
	mediump vec3 v = to_cam / max(0.001, cam_dist);
	mediump vec3 light_dir = normalize(-global_sun_dir);
	lowp float overcast = global_weather_data.y;
	lowp float wetness = global_weather_data.x;

	lowp float ndotl = dot(n, light_dir);
	lowp float ramp_mid = smoothstep(cel_threshold_a - 0.04, cel_threshold_a + 0.06, ndotl);
	lowp float ramp_hi = smoothstep(cel_threshold_b - 0.05, cel_threshold_b + 0.08, ndotl);
	lowp vec3 cool_shadow = mix(shadow_tint.rgb, shadow_tint.rgb * 0.84, overcast);
	lowp vec3 cel_ramp = mix(cool_shadow, vec3(1.0), ramp_mid * 0.68 + ramp_hi * 0.32);

	lowp float sss_band = exp(-abs(ndotl - cel_threshold_a) * 6.0) * sss_strength;
	lowp vec3 hemi_bounce = mix(vec3(0.24, 0.26, 0.30), global_fog_color.rgb * 0.32 + vec3(0.72), n.y * 0.5 + 0.5);
	lowp vec3 lit_col = base_tex * (cel_ramp * global_sun_color.rgb * hemi_bounce + sss_color.rgb * sss_band);
	lit_col *= mix(1.0, 0.85, wetness * 0.45);

	mediump vec3 half_vec = normalize(light_dir + v);
	lowp float ndoth = max(dot(n, half_vec), 0.0);
	lowp float spec = smoothstep(0.56, 0.72, pow(ndoth, mix(18.0, 48.0, wetness) * 0.28)) * (spec_strength + wetness * 0.45);

	lowp float ndotv = clamp(1.0 - max(dot(n, v), 0.0), 0.0, 1.0);
	lowp float back_bias = smoothstep(-0.35, 0.85, dot(-v, light_dir));
	lowp float rim = smoothstep(0.42, 0.72, pow(ndotv, rim_power)) * (rim_strength * (0.45 + 0.65 * back_bias) + wetness * 0.35);

	lowp vec3 final_col = lit_col + global_sun_color.rgb * spec + mix(rim_color.rgb, global_sun_color.rgb, 0.25) * rim;
	final_col = mix(final_col, vec3(1.0, 0.24, 0.18), telegraph_glow * (0.45 + 0.55 * ndotv));
	final_col = mix(final_col, vec3(1.0, 0.96, 0.88), hit_flash);

	lowp float fog_factor = clamp((cam_dist - fog_start) / max(1.0, fog_end - fog_start), 0.0, 1.0);
	lowp float mie = pow(max(dot(-v, light_dir), 0.0), 6.0) * (1.0 - overcast * 0.8) * 0.30;
	ALBEDO = mix(final_col, mix(global_fog_color.rgb, global_sun_color.rgb, mie), fog_factor * 0.75);
}
```

**res://assets/shaders/anime_outline.gdshader**
```glsl
shader_type spatial;
render_mode unshaded, cull_front;

global uniform lowp vec4 global_fog_color;

uniform lowp vec4 outline_color : source_color = vec4(0.08, 0.06, 0.12, 1.0);
uniform highp float outline_width : hint_range(0.002, 0.04) = 0.014;
uniform highp float max_dist_scale : hint_range(0.5, 4.0) = 2.2;

varying highp vec3 v_world_pos;

void vertex() {
	highp vec3 w_pos = (MODEL_MATRIX * vec4(VERTEX, 1.0)).xyz;
	highp float cam_dist = length(CAMERA_POSITION_WORLD - w_pos);
	highp float dist_factor = clamp(cam_dist * 0.12, 0.65, max_dist_scale);
	VERTEX += normalize(NORMAL) * (outline_width * dist_factor);
	v_world_pos = (MODEL_MATRIX * vec4(VERTEX, 1.0)).xyz;
}

void fragment() {
	highp float cam_dist = length(CAMERA_POSITION_WORLD - v_world_pos);
	lowp float fog_factor = clamp((cam_dist - 60.0) / 115.0, 0.0, 1.0);
	ALBEDO = mix(outline_color.rgb, global_fog_color.rgb, fog_factor * 0.72);
}
```

**res://assets/shaders/energy.gdshader**
```glsl
shader_type spatial;
render_mode unshaded, cull_disabled, blend_add;

group_uniforms Energy;
uniform sampler2D mask_tex : source_color, filter_linear_mipmap, hint_default_white;
uniform lowp vec4 core_color : source_color = vec4(0.88, 0.98, 1.0, 1.0);
uniform lowp vec4 edge_color : source_color = vec4(0.22, 0.72, 1.0, 1.0);
uniform lowp float intensity : hint_range(0.2, 5.0) = 2.1;
uniform lowp float edge_fade_power : hint_range(0.5, 4.0) = 1.6;

group_uniforms Scroll;
uniform lowp vec2 scroll_speed_a = vec2(1.4, 0.4);
uniform lowp vec2 scroll_speed_b = vec2(-0.9, 1.1);

varying lowp vec2 v_uv_a;
varying lowp vec2 v_uv_b;
varying lowp vec2 v_uv_base;
varying mediump vec3 v_world_normal;
varying mediump vec3 v_view_dir;

void vertex() {
	highp float t_wrap = mod(TIME, 62.8318);
	highp vec3 world_pos = (MODEL_MATRIX * vec4(VERTEX, 1.0)).xyz;
	v_uv_base = UV;
	v_uv_a = UV + scroll_speed_a * t_wrap;
	v_uv_b = UV * 1.4 + scroll_speed_b * t_wrap;
	v_world_normal = normalize((MODEL_MATRIX * vec4(NORMAL, 0.0)).xyz);
	v_view_dir = normalize(CAMERA_POSITION_WORLD - world_pos);
}

void fragment() {
	lowp vec3 pack_a = texture(mask_tex, v_uv_a).rgb;
	lowp vec3 pack_b = texture(mask_tex, v_uv_b).rgb;

	lowp float wave_a = sin(v_uv_a.x * 12.566) * 0.35 + 0.65;
	lowp float wave_b = cos(v_uv_b.y * 9.424) * 0.35 + 0.65;
	lowp float energy_mask = clamp(pack_a.r * pack_b.g * wave_a * wave_b, 0.0, 1.0);

	lowp float ndotv = max(dot(normalize(v_world_normal), normalize(v_view_dir)), 0.0);
	lowp float soft_edge = pow(ndotv, edge_fade_power);
	lowp float uv_edge = smoothstep(0.0, 0.18, v_uv_base.x) * (1.0 - smoothstep(0.82, 1.0, v_uv_base.x));
	lowp float alpha_val = clamp(energy_mask * soft_edge * (0.45 + 0.55 * uv_edge), 0.0, 1.0);

	lowp vec3 final_col = mix(edge_color.rgb, core_color.rgb, smoothstep(0.35, 0.88, energy_mask));
	ALBEDO = final_col * intensity * COLOR.rgb;
	ALPHA = alpha_val * edge_color.a * COLOR.a;
}
```

**res://data/schemas/game_cfg.gd**
```gdscript
class_name GameCfg
extends Resource
## Global AOIVerse simulation and Xianxia combat tuning config.

@export var gravity: float = 24.0
@export var crit_mult: float = 1.65
@export var aim_assist: bool = true
@export var aim_assist_power: float = 0.45
@export var coyote_sec: float = 0.14
@export var jump_buffer_sec: float = 0.14
@export var dash_cooldown_sec: float = 0.65
@export var skill_cooldown_sec: float = 4.5
@export var perfect_dodge_window_m: float = 6.5
@export var hitstop_light_sec: float = 0.032
@export var hitstop_heavy_sec: float = 0.062
```

**res://data/schemas/char_data.gd**
```gdscript
class_name CharData
extends Resource
## Playable Cultivator configuration for AOIVerse.

@export var id: StringName = &""
@export var name_key: String = ""
@export var title_key: String = ""
@export var rarity: ItemData.Rarity = ItemData.Rarity.EPIC
@export var base_hp: float = 1050.0
@export var base_stam: float = 110.0
@export var base_atk: float = 130.0
@export var base_def: float = 85.0
@export var move_speed: float = 7.4
@export var sprint_speed: float = 10.8
@export var flight_speed: float = 18.0
@export var dash_cost: float = 18.0
@export var default_weapon_id: StringName = &"wpn_qingyun_blade"
@export var primary_color: Color = Color(0.18, 0.36, 0.58, 1.0)
@export var accent_color: Color = Color(0.42, 0.92, 1.0, 1.0)
```

**res://data/schemas/weapon_data.gd**
```gdscript
class_name WeaponData
extends Resource
## Spirit Sword & Martial Art config for Xianxia melee & Sword Qi combat.

@export var id: StringName = &""
@export var name_key: String = ""
@export var desc_key: String = ""
@export var rarity: ItemData.Rarity = ItemData.Rarity.RARE
@export var base_dmg: float = 48.0
@export var crit_rate: float = 0.22
@export var crit_mult: float = 1.65
@export var poise_dmg: float = 28.0
@export var attack_cadence: float = 0.27
@export var slash_range: float = 3.4
@export var slash_arc_deg: float = 135.0
@export var qi_wave_speed: float = 44.0
@export var qi_wave_range: float = 28.0
@export var blade_length: float = 1.55
@export var blade_color: Color = Color(0.38, 0.94, 1.0, 1.0)
@export var qi_color: Color = Color(0.58, 0.96, 1.0, 1.0)
```

**res://data/schemas/item_data.gd**
```gdscript
class_name ItemData
extends Resource
## Inventory item config for AOIVerse.

enum Category {
	WEAPON,
	CONSUMABLE,
	MATERIAL,
	MANUAL,
}

enum Rarity {
	COMMON,
	UNCOMMON,
	RARE,
	EPIC,
	LEGENDARY,
}

@export var id: StringName = &""
@export var name_key: String = ""
@export var desc_key: String = ""
@export var category: Category = Category.MATERIAL
@export var rarity: Rarity = Rarity.COMMON
@export var max_stack: int = 999
@export var heal_amount: float = 0.0
@export var qi_amount: float = 0.0
@export var accent_color: Color = Color(0.55, 0.88, 1.0, 1.0)
```

**res://data/schemas/quest_data.gd**
```gdscript
class_name QuestData
extends Resource
## Quest contract for Sanctum exploration and Wave Trials.

enum ObjectiveType {
	KILL_CONSTRUCTS,
	CLEAR_WAVE,
	INSPECT_SHRINE,
}

@export var id: StringName = &""
@export var title_key: String = ""
@export var desc_key: String = ""
@export var obj_key: String = ""
@export var obj_type: ObjectiveType = ObjectiveType.KILL_CONSTRUCTS
@export var target_count: int = 5
@export var reward_gold: int = 120
@export var reward_jade: int = 2
```

**res://data/data_registry.gd**
```gdscript
class_name DataRegistry
extends RefCounted
## Typed runtime registry for CharData, WeaponData, ItemData, and QuestData tables.

const CHAR_PATHS: PackedStringArray = [
	"res://data/tables/chars/char_qingyun.tres",
	"res://data/tables/chars/char_xuanming.tres",
]
const WEAPON_PATHS: PackedStringArray = [
	"res://data/tables/weapons/wpn_qingyun_blade.tres",
	"res://data/tables/weapons/wpn_jade_skybreaker.tres",
]
const ITEM_PATHS: PackedStringArray = [
	"res://data/tables/items/item_spirit_jade.tres",
	"res://data/tables/items/item_healing_elixir.tres",
	"res://data/tables/items/item_sword_manual.tres",
]
const QUEST_PATHS: PackedStringArray = [
	"res://data/tables/quests/quest_sanctum_trial.tres",
	"res://data/tables/quests/quest_construct_purge.tres",
]

var chars: Dictionary[StringName, CharData] = {}
var weapons: Dictionary[StringName, WeaponData] = {}
var items: Dictionary[StringName, ItemData] = {}
var quests: Dictionary[StringName, QuestData] = {}
var char_order: Array[CharData] = []
var weapon_order: Array[WeaponData] = []
var item_order: Array[ItemData] = []
var quest_order: Array[QuestData] = []


func load_all() -> void:
	chars.clear()
	weapons.clear()
	items.clear()
	quests.clear()
	char_order.clear()
	weapon_order.clear()
	item_order.clear()
	quest_order.clear()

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
				item_order.append(it)

	for p: String in QUEST_PATHS:
		if ResourceLoader.exists(p):
			var q: QuestData = ResourceLoader.load(p) as QuestData
			if q != null and not q.id.is_empty():
				quests[q.id] = q
				quest_order.append(q)


func get_char(cid: StringName) -> CharData:
	if chars.has(cid):
		return chars[cid]
	return char_order[0] if not char_order.is_empty() else null


func get_weapon(wid: StringName) -> WeaponData:
	if weapons.has(wid):
		return weapons[wid]
	return weapon_order[0] if not weapon_order.is_empty() else null


func get_item(iid: StringName) -> ItemData:
	return items.get(iid, null)


func get_quest(qid: StringName) -> QuestData:
	return quests.get(qid, null)
```

**res://data/tables/game_cfg.tres**
```ini
[gd_resource type="Resource" script_class="GameCfg" load_steps=2 format=3]

[ext_resource type="Script" path="res://data/schemas/game_cfg.gd" id="1_cfg"]

[resource]
script = ExtResource("1_cfg")
gravity = 24.0
crit_mult = 1.65
aim_assist = true
aim_assist_power = 0.45
coyote_sec = 0.14
jump_buffer_sec = 0.14
dash_cooldown_sec = 0.65
skill_cooldown_sec = 4.5
perfect_dodge_window_m = 6.5
hitstop_light_sec = 0.032
hitstop_heavy_sec = 0.062
```

**res://data/tables/chars/char_qingyun.tres**
```ini
[gd_resource type="Resource" script_class="CharData" load_steps=2 format=3]

[ext_resource type="Script" path="res://data/schemas/char_data.gd" id="1_char"]

[resource]
script = ExtResource("1_char")
id = &"char_qingyun"
name_key = "CHAR_QINGYUN"
title_key = "CHAR_QINGYUN_TITLE"
rarity = 3
base_hp = 1080.0
base_stam = 110.0
base_atk = 132.0
base_def = 92.0
move_speed = 7.4
sprint_speed = 10.8
flight_speed = 18.0
dash_cost = 18.0
default_weapon_id = &"wpn_qingyun_blade"
primary_color = Color(0.18, 0.36, 0.58, 1)
accent_color = Color(0.42, 0.92, 1, 1)
```

**res://data/tables/chars/char_xuanming.tres**
```ini
[gd_resource type="Resource" script_class="CharData" load_steps=2 format=3]

[ext_resource type="Script" path="res://data/schemas/char_data.gd" id="1_char"]

[resource]
script = ExtResource("1_char")
id = &"char_xuanming"
name_key = "CHAR_XUANMING"
title_key = "CHAR_XUANMING_TITLE"
rarity = 4
base_hp = 920.0
base_stam = 130.0
base_atk = 154.0
base_def = 72.0
move_speed = 8.1
sprint_speed = 11.8
flight_speed = 20.5
dash_cost = 14.0
default_weapon_id = &"wpn_jade_skybreaker"
primary_color = Color(0.24, 0.16, 0.44, 1)
accent_color = Color(0.86, 0.52, 1, 1)
```

**res://data/tables/weapons/wpn_qingyun_blade.tres**
```ini
[gd_resource type="Resource" script_class="WeaponData" load_steps=2 format=3]

[ext_resource type="Script" path="res://data/schemas/weapon_data.gd" id="1_wpn"]

[resource]
script = ExtResource("1_wpn")
id = &"wpn_qingyun_blade"
name_key = "WPN_QINGYUN_BLADE"
desc_key = "WPN_QINGYUN_DESC"
rarity = 3
base_dmg = 52.0
crit_rate = 0.24
crit_mult = 1.7
poise_dmg = 24.0
attack_cadence = 0.25
slash_range = 3.5
slash_arc_deg = 135.0
qi_wave_speed = 46.0
qi_wave_range = 28.0
blade_length = 1.55
blade_color = Color(0.4, 0.94, 1, 1)
qi_color = Color(0.55, 0.98, 1, 1)
```

**res://data/tables/weapons/wpn_jade_skybreaker.tres**
```ini
[gd_resource type="Resource" script_class="WeaponData" load_steps=2 format=3]

[ext_resource type="Script" path="res://data/schemas/weapon_data.gd" id="1_wpn"]

[resource]
script = ExtResource("1_wpn")
id = &"wpn_jade_skybreaker"
name_key = "WPN_JADE_SKYBREAKER"
desc_key = "WPN_JADE_SKYBREAKER_DESC"
rarity = 4
base_dmg = 74.0
crit_rate = 0.3
crit_mult = 1.9
poise_dmg = 42.0
attack_cadence = 0.33
slash_range = 4.2
slash_arc_deg = 165.0
qi_wave_speed = 52.0
qi_wave_range = 34.0
blade_length = 1.85
blade_color = Color(1, 0.82, 0.38, 1)
qi_color = Color(1, 0.88, 0.48, 1)
```

**res://data/tables/items/item_spirit_jade.tres**
```ini
[gd_resource type="Resource" script_class="ItemData" load_steps=2 format=3]

[ext_resource type="Script" path="res://data/schemas/item_data.gd" id="1_item"]

[resource]
script = ExtResource("1_item")
id = &"item_spirit_jade"
name_key = "ITEM_SPIRIT_JADE"
desc_key = "ITEM_SPIRIT_JADE_DESC"
category = 2
rarity = 4
max_stack = 999
accent_color = Color(0.45, 0.94, 0.88, 1)
```

**res://data/tables/items/item_healing_elixir.tres**
```ini
[gd_resource type="Resource" script_class="ItemData" load_steps=2 format=3]

[ext_resource type="Script" path="res://data/schemas/item_data.gd" id="1_item"]

[resource]
script = ExtResource("1_item")
id = &"item_healing_elixir"
name_key = "ITEM_HEALING_ELIXIR"
desc_key = "ITEM_HEALING_ELIXIR_DESC"
category = 1
rarity = 2
max_stack = 99
heal_amount = 380.0
qi_amount = 20.0
accent_color = Color(0.42, 0.96, 0.56, 1)
```

**res://data/tables/items/item_sword_manual.tres**
```ini
[gd_resource type="Resource" script_class="ItemData" load_steps=2 format=3]

[ext_resource type="Script" path="res://data/schemas/item_data.gd" id="1_item"]

[resource]
script = ExtResource("1_item")
id = &"item_sword_manual"
name_key = "ITEM_SWORD_MANUAL"
desc_key = "ITEM_SWORD_MANUAL_DESC"
category = 3
rarity = 3
max_stack = 99
accent_color = Color(0.98, 0.82, 0.4, 1)
```

**res://data/tables/quests/quest_sanctum_trial.tres**
```ini
[gd_resource type="Resource" script_class="QuestData" load_steps=2 format=3]

[ext_resource type="Script" path="res://data/schemas/quest_data.gd" id="1_q"]

[resource]
script = ExtResource("1_q")
id = &"quest_sanctum_trial"
title_key = "QST_TRIAL_TITLE"
desc_key = "QST_TRIAL_DESC"
obj_key = "QST_TRIAL_OBJ"
obj_type = 1
target_count = 3
reward_gold = 350
reward_jade = 5
```

**res://data/tables/quests/quest_construct_purge.tres**
```ini
[gd_resource type="Resource" script_class="QuestData" load_steps=2 format=3]

[ext_resource type="Script" path="res://data/schemas/quest_data.gd" id="1_q"]

[resource]
script = ExtResource("1_q")
id = &"quest_construct_purge"
title_key = "QST_PURGE_TITLE"
desc_key = "QST_PURGE_DESC"
obj_key = "QST_PURGE_OBJ"
obj_type = 0
target_count = 6
reward_gold = 180
reward_jade = 3
```

**res://data/locale/strings.json**
```json
{
  "en": {
    "GAME_TITLE": "AOIVerse",
    "GAME_SUBTITLE": "Celestial Sword Sanctum · Offline Action RPG",
    "STATUS_OFFLINE_READY": "Offline Local Realm Ready",
    "BTN_CONTINUE": "CONTINUE",
    "BTN_MAIN_MENU": "MAIN MENU",
    "BTN_PLAY": "PLAY / SAVES",
    "BTN_SETTINGS": "SETTINGS",
    "BTN_CREDITS": "CREDITS & NOTICES",
    "BTN_QUIT": "QUIT",
    "BTN_RESUME": "RESUME",
    "BTN_SAVE_NOW": "SAVE PROGRESS",
    "BTN_RESTART": "RESTART TRIAL",
    "BTN_RETURN_MENU": "MAIN MENU",
    "BTN_START_TRIAL": "START TRIAL",
    "BTN_CONFIRM": "CONFIRM",
    "BTN_CANCEL": "CANCEL",
    "BTN_CLOSE": "CLOSE",
    "BTN_CREATE_SLOT": "NEW CULTIVATOR",
    "BTN_LOAD_SLOT": "ENTER REALM",
    "BTN_RENAME": "RENAME",
    "BTN_DELETE": "DELETE",
    "BTN_BREAKTHROUGH": "REALM BREAKTHROUGH",
    "BTN_USE": "USE",
    "BTN_EQUIP": "EQUIP",
    "BTN_DISCARD": "DISCARD",
    "BTN_TRACK": "TRACK",
    "BTN_UNTRACK": "UNTRACK",
    "BTN_FAST_TRAVEL": "TELEPORT",
    "BTN_HUD_EDIT": "CUSTOMIZE HUD",
    "BTN_RESET_DEFAULTS": "RESET DEFAULTS",
    "BTN_SAVE_LAYOUT": "SAVE LAYOUT",
    "LBL_SAVES_TITLE": "LOCAL SAVE REALMS",
    "LBL_EMPTY_SLOT": "Empty Soul Scroll",
    "LBL_CORRUPT_SLOT": "Corrupted Scroll (Recoverable)",
    "LBL_NO_SAVES": "No save scrolls found. Create a new Cultivator scroll to begin.",
    "LBL_HUB_TITLE": "SANCTUM HUB",
    "LBL_CHARACTER": "Cultivator",
    "LBL_INVENTORY": "Spirit Bag",
    "LBL_QUESTS": "Dao Journal",
    "LBL_WORLD_MAP": "Sanctum Map",
    "LBL_REALM_LV": "Realm Lv.%d",
    "LBL_SETTINGS_TITLE": "SYSTEM SETTINGS",
    "LBL_GRAPHICS": "Graphics",
    "LBL_AUDIO": "Audio",
    "LBL_CONTROLS": "Controls",
    "LBL_ACCESSIBILITY": "Accessibility",
    "LBL_LANGUAGE": "Language",
    "LBL_GRAPHICS_TIER": "Quality Preset",
    "LBL_ATMOS_PRESET": "Sky & Weather",
    "LBL_MASTER_VOL": "Master Volume",
    "LBL_BGM_VOL": "Music Volume",
    "LBL_SFX_VOL": "SFX Volume",
    "LBL_UI_VOL": "UI Volume",
    "LBL_LOOK_SENS": "Camera Sensitivity",
    "LBL_INVERT_Y": "Invert Y Axis",
    "LBL_AIM_ASSIST": "Target Assist",
    "LBL_TEXT_SCALE": "UI Text Scale",
    "LBL_REDUCED_MOTION": "Reduced Motion",
    "LBL_HIGH_CONTRAST": "High Contrast UI",
    "LBL_CAM_SHAKE": "Camera Shake",
    "LBL_PAUSED": "SANCTUM PAUSED",
    "LBL_DEFEATED": "SPIRIT SHATTERED",
    "LBL_NEW_RECORD": "NEW REALM RECORD!",
    "LBL_EMPTY_BAG": "Your Spirit Bag has no items in this category.",
    "LBL_EMPTY_QUESTS": "No quests in this section.",
    "LBL_CREDITS_BODY": "AOIVerse v0.3.0\nBuilt with Godot 4.8-stable (GL Compatibility · Jolt Physics)\nSingle-Player Offline-First Android Landscape Edition.",
    "BOSS_TITLE": "SANCTUM GUARDIAN",
    "ATMOS_DUSK": "Celestial Dusk",
    "ATMOS_DAY": "Jade Daylight",
    "ATMOS_STORM": "Thunderstorm Night",
    "HUD_SPRINT": "SPRINT",
    "HUD_JUMP": "JUMP",
    "HUD_DASH": "DODGE",
    "HUD_ATTACK": "SLASH",
    "HUD_HEAVY": "HEAVY",
    "HUD_FLIGHT": "FLIGHT",
    "HUD_SKILL": "BLADES",
    "HUD_ULTIMATE": "HEAVEN",
    "HUD_LOCK": "LOCK",
    "HUD_INTERACT": "INTERACT",
    "HUD_WAVE": "WAVE",
    "HUD_SCORE": "SCORE",
    "HUD_FLIGHT_ON": "SWORD FLIGHT ACTIVE",
    "HUD_PERFECT_DODGE": "PERFECT DODGE! +25 QI",
    "HUD_POISE_BREAK": "SHIELD SHATTERED!",
    "PHASE_WAIT": "SANCTUM EXPLORATION",
    "PHASE_WARMUP": "GATHERING QI...",
    "PHASE_ACTIVE": "TRIAL COMBAT",
    "PHASE_POST": "TRIAL CONCLUDED",
    "CHAR_QINGYUN": "Qingyun Swordmaster",
    "CHAR_QINGYUN_TITLE": "Azure Cloud Sect",
    "CHAR_XUANMING": "Xuanming Phantom",
    "CHAR_XUANMING_TITLE": "Nightshade Pavilion",
    "WPN_QINGYUN_BLADE": "Azure Cloud Blade",
    "WPN_QINGYUN_DESC": "Swift spirit sword emitting azure crescent Sword Qi.",
    "WPN_JADE_SKYBREAKER": "Jade Skybreaker",
    "WPN_JADE_SKYBREAKER_DESC": "Heavy imperial blade shattering enemy poise shields.",
    "ITEM_SPIRIT_JADE": "Spirit Jade",
    "ITEM_SPIRIT_JADE_DESC": "Condensed Qi crystal used for Realm Breakthroughs.",
    "ITEM_HEALING_ELIXIR": "Jade Dew Elixir",
    "ITEM_HEALING_ELIXIR_DESC": "Restores 380 HP and +20 Spirit Qi immediately.",
    "ITEM_SWORD_MANUAL": "Sword Intent Scroll",
    "ITEM_SWORD_MANUAL_DESC": "Ancient cultivation manual from Sanctum chests.",
    "QST_TRIAL_TITLE": "Trial of the Sanctum",
    "QST_TRIAL_DESC": "Activate the Trial Altar and survive 3 waves of Sanctum Constructs.",
    "QST_TRIAL_OBJ": "Clear Trial Waves",
    "QST_PURGE_TITLE": "Purge Rogue Constructs",
    "QST_PURGE_DESC": "Defeat corrupted spirit constructs roaming the Sanctum.",
    "QST_PURGE_OBJ": "Constructs Defeated",
    "MSG_WAVE_START": "Wave %d Incoming!",
    "MSG_WAVE_CLEAR": "Wave %d Cleared! (+%d Gold)",
    "MSG_SAVE_OK": "Progress saved to local scroll.",
    "MSG_SAVE_ERR": "Save failed! Check device storage.",
    "MSG_DELETE_CONFIRM": "Delete save scroll '%s'? All local progress in this slot will be lost.",
    "MSG_DISCARD_CONFIRM": "Discard 1x %s?",
    "MSG_EXIT_CONFIRM": "Return to Main Menu? Unsaved world progress may be lost.",
    "MSG_QUIT_CONFIRM": "Exit AOIVerse?"
  },
  "vi": {
    "GAME_TITLE": "AOIVerse",
    "GAME_SUBTITLE": "Thiên Kiếm Bí Cảnh · Tu Tiên Hành Động",
    "STATUS_OFFLINE_READY": "Sẵn Sàng Chơi Ngoại Tuyến",
    "BTN_CONTINUE": "TIẾP TỤC",
    "BTN_MAIN_MENU": "MÀN HÌNH CHÍNH",
    "BTN_PLAY": "CHƠI / BẢN LƯU",
    "BTN_SETTINGS": "CÀI ĐẶT",
    "BTN_CREDITS": "THÔNG TIN",
    "BTN_QUIT": "THOÁT GAME",
    "BTN_RESUME": "TIẾP TỤC",
    "BTN_SAVE_NOW": "LƯU TIẾN ĐỘ",
    "BTN_RESTART": "THỬ THÁCH LẠI",
    "BTN_RETURN_MENU": "VỀ MENU CHÍNH",
    "BTN_START_TRIAL": "KHAI MỞ THỬ THÁCH",
    "BTN_CONFIRM": "XÁC NHẬN",
    "BTN_CANCEL": "HỦY BỎ",
    "BTN_CLOSE": "ĐÓNG",
    "BTN_CREATE_SLOT": "TẠO TU SĨ MỚI",
    "BTN_LOAD_SLOT": "VÀO BÍ CẢNH",
    "BTN_RENAME": "ĐỔI TÊN",
    "BTN_DELETE": "XÓA",
    "BTN_BREAKTHROUGH": "ĐỘT PHÁ CẢNH GIỚI",
    "BTN_USE": "SỬ DỤNG",
    "BTN_EQUIP": "TRANG BỊ",
    "BTN_DISCARD": "VỨT BỎ",
    "BTN_TRACK": "THEO DÕI",
    "BTN_UNTRACK": "BỎ THEO DÕI",
    "BTN_FAST_TRAVEL": "TRUYỀN TỐNG",
    "BTN_HUD_EDIT": "TÙY CHỈNH HUD",
    "BTN_RESET_DEFAULTS": "MẶC ĐỊNH",
    "BTN_SAVE_LAYOUT": "LƯU BỐ CỤC",
    "LBL_SAVES_TITLE": "NGỌC GIẢN LƯU TRỮ",
    "LBL_EMPTY_SLOT": "Ngọc Giản Trống",
    "LBL_CORRUPT_SLOT": "Bản Lưu Lỗi (Có Thể Khôi Phục)",
    "LBL_NO_SAVES": "Chưa có ngọc giản lưu trữ. Hãy tạo Tu Sĩ mới.",
    "LBL_HUB_TITLE": "THIÊN KIẾM TỔNG ĐÀI",
    "LBL_CHARACTER": "Tu Sĩ",
    "LBL_INVENTORY": "Túi Trữ Vật",
    "LBL_QUESTS": "Nhiệm Vụ Đạo Lộ",
    "LBL_WORLD_MAP": "Bản Đồ Bí Cảnh",
    "LBL_REALM_LV": "Cảnh Giới Tầng %d",
    "LBL_SETTINGS_TITLE": "THIẾT LẬP HỆ THỐNG",
    "LBL_GRAPHICS": "Đồ Họa",
    "LBL_AUDIO": "Âm Thanh",
    "LBL_CONTROLS": "Điều Khiển",
    "LBL_ACCESSIBILITY": "Trợ Năng",
    "LBL_LANGUAGE": "Ngôn Ngữ",
    "LBL_GRAPHICS_TIER": "Chất Lượng Đồ Họa",
    "LBL_ATMOS_PRESET": "Thiên Thời & Khí Hậu",
    "LBL_MASTER_VOL": "Âm Lượng Tổng",
    "LBL_BGM_VOL": "Nhạc Nền",
    "LBL_SFX_VOL": "Hiệu Ứng Âm Thanh",
    "LBL_UI_VOL": "Âm Thanh Giao Diện",
    "LBL_LOOK_SENS": "Độ Nhạy Xoay Camera",
    "LBL_INVERT_Y": "Đảo Ngược Trục Dọc",
    "LBL_AIM_ASSIST": "Hỗ Trợ Khóa Mục Tiêu",
    "LBL_TEXT_SCALE": "Cỡ Chữ Giao Diện",
    "LBL_REDUCED_MOTION": "Giảm Chuyển Động",
    "LBL_HIGH_CONTRAST": "Tương Phản Cao",
    "LBL_CAM_SHAKE": "Rung Chấn Chiến Đấu",
    "LBL_PAUSED": "TẠM DỪNG",
    "LBL_DEFEATED": "NGUYÊN THẦN TAN RÃ",
    "LBL_NEW_RECORD": "KỶ LỤC ĐẠO LỘ MỚI!",
    "LBL_EMPTY_BAG": "Túi Trữ Vật hiện trống ở mục này.",
    "LBL_EMPTY_QUESTS": "Chưa có nhiệm vụ trong mục này.",
    "LBL_CREDITS_BODY": "AOIVerse v0.3.0\nXây dựng trên Godot 4.8-stable (GL Compatibility · Jolt Physics)\nPhiên bản Chơi Đơn Ngoại Tuyến Cho Android.",
    "BOSS_TITLE": "TRẤN CẢNH MA TƯỚNG",
    "ATMOS_DUSK": "Hoàng Hôn Tiên Cảnh",
    "ATMOS_DAY": "Bích Ngọc Ban Ngày",
    "ATMOS_STORM": "Đêm Bão Lôi Đình",
    "HUD_SPRINT": "CHẠY",
    "HUD_JUMP": "NHẢY",
    "HUD_DASH": "LƯỚT",
    "HUD_ATTACK": "CHÉM",
    "HUD_HEAVY": "TRỌNG KÍCH",
    "HUD_FLIGHT": "NGỰ KIẾM",
    "HUD_SKILL": "KIẾM VŨ",
    "HUD_ULTIMATE": "THIÊN KIẾM",
    "HUD_LOCK": "KHÓA",
    "HUD_INTERACT": "TƯƠNG TÁC",
    "HUD_WAVE": "ĐỢT",
    "HUD_SCORE": "ĐIỂM",
    "HUD_FLIGHT_ON": "NGỰ KIẾM PHI HÀNH",
    "HUD_PERFECT_DODGE": "CỰC HẠN NÉ! +25 LINH LỰC",
    "HUD_POISE_BREAK": "PHÁ HỘ THUẪN!",
    "PHASE_WAIT": "DU NGOẠN BÍ CẢNH",
    "PHASE_WARMUP": "TỤ KHÍ...",
    "PHASE_ACTIVE": "CHIẾN ĐẤU THỬ THÁCH",
    "PHASE_POST": "KẾT THÚC",
    "CHAR_QINGYUN": "Thanh Vân Kiếm Tu",
    "CHAR_QINGYUN_TITLE": "Thanh Vân Kiếm Tông",
    "CHAR_XUANMING": "Huyền Minh Ảnh Sát",
    "CHAR_XUANMING_TITLE": "Huyền Minh Dạ Các",
    "WPN_QINGYUN_BLADE": "Thanh Vân Linh Kiếm",
    "WPN_QINGYUN_DESC": "Linh kiếm thanh thoát phóng kiếm khí Thanh Vân.",
    "WPN_JADE_SKYBREAKER": "Ngọc Tiêu Phá Quân",
    "WPN_JADE_SKYBREAKER_DESC": "Trọng kiếm hoàng kim phá nát hộ thuẫn đối phương.",
    "ITEM_SPIRIT_JADE": "Linh Ngọc",
    "ITEM_SPIRIT_JADE_DESC": "Tinh thể linh khí dùng để Đột Phá Cảnh Giới.",
    "ITEM_HEALING_ELIXIR": "Ngọc Lộ Đan",
    "ITEM_HEALING_ELIXIR_DESC": "Hồi ngay 380 Sinh Lực và +20 Linh Lực.",
    "ITEM_SWORD_MANUAL": "Kiếm Ý Bí Tịch",
    "ITEM_SWORD_MANUAL_DESC": "Tàn quyển cổ xưa thu thập từ rương Bí Cảnh.",
    "QST_TRIAL_TITLE": "Thử Thách Bí Cảnh",
    "QST_TRIAL_DESC": "Khai mở Tế Đàn và vượt qua 3 đợt Khôi Lỗi.",
    "QST_TRIAL_OBJ": "Vượt Đợt Thử Thách",
    "QST_PURGE_TITLE": "Trừ Khử Khôi Lỗi",
    "QST_PURGE_DESC": "Tiêu diệt các Khôi Lỗi trấn giữ Bí Cảnh.",
    "QST_PURGE_OBJ": "Khôi Lỗi Đã Diệt",
    "MSG_WAVE_START": "Đợt Khôi Lỗi Thứ %d Xuất Hiện!",
    "MSG_WAVE_CLEAR": "Vượt Ải %d! (+%d Vàng)",
    "MSG_SAVE_OK": "Đã lưu tiến độ vào ngọc giản.",
    "MSG_SAVE_ERR": "Lưu thất bại! Kiểm tra bộ nhớ máy.",
    "MSG_DELETE_CONFIRM": "Xóa ngọc giản '%s'? Toàn bộ tiến độ sẽ mất.",
    "MSG_DISCARD_CONFIRM": "Vứt bỏ 1x %s?",
    "MSG_EXIT_CONFIRM": "Quay về Menu Chính? Tiến độ chưa lưu có thể bị mất.",
    "MSG_QUIT_CONFIRM": "Thoát khỏi AOIVerse?"
  },
  "ja": {
    "GAME_TITLE": "AOIVerse",
    "GAME_SUBTITLE": "天剣聖域 · オフラインアクションRPG",
    "STATUS_OFFLINE_READY": "オフラインプレイ準備完了",
    "BTN_CONTINUE": "つづきから",
    "BTN_MAIN_MENU": "メインメニュー",
    "BTN_PLAY": "プレイ / セーブ",
    "BTN_SETTINGS": "設定",
    "BTN_CREDITS": "クレジット",
    "BTN_QUIT": "終了",
    "BTN_RESUME": "再開",
    "BTN_SAVE_NOW": "セーブする",
    "BTN_RESTART": "再挑戦",
    "BTN_RETURN_MENU": "メニューへ戻る",
    "BTN_START_TRIAL": "試練開始",
    "BTN_CONFIRM": "確認",
    "BTN_CANCEL": "キャンセル",
    "BTN_CLOSE": "閉じる",
    "BTN_CREATE_SLOT": "新規作成",
    "BTN_LOAD_SLOT": "聖域へ入る",
    "BTN_RENAME": "名前変更",
    "BTN_DELETE": "削除",
    "BTN_BREAKTHROUGH": "境界突破",
    "BTN_USE": "使用",
    "BTN_EQUIP": "装備",
    "BTN_DISCARD": "破棄",
    "BTN_TRACK": "追跡",
    "BTN_UNTRACK": "解除",
    "BTN_FAST_TRAVEL": "転移",
    "BTN_HUD_EDIT": "HUD編集",
    "BTN_RESET_DEFAULTS": "初期化",
    "BTN_SAVE_LAYOUT": "配置保存",
    "LBL_SAVES_TITLE": "ローカルセーブ選択",
    "LBL_EMPTY_SLOT": "空きスロット",
    "LBL_CORRUPT_SLOT": "破損データ",
    "LBL_NO_SAVES": "セーブがありません。新規作成してください。",
    "LBL_HUB_TITLE": "聖域ハブ",
    "LBL_CHARACTER": "修行者",
    "LBL_INVENTORY": "所持品",
    "LBL_QUESTS": "任務日誌",
    "LBL_WORLD_MAP": "聖域地図",
    "LBL_REALM_LV": "境界 Lv.%d",
    "LBL_SETTINGS_TITLE": "システム設定",
    "LBL_GRAPHICS": "画質",
    "LBL_AUDIO": "音声",
    "LBL_CONTROLS": "操作",
    "LBL_ACCESSIBILITY": "アクセシビリティ",
    "LBL_LANGUAGE": "言語",
    "LBL_GRAPHICS_TIER": "画質プリセット",
    "LBL_ATMOS_PRESET": "空と天候",
    "LBL_MASTER_VOL": "マスター音量",
    "LBL_BGM_VOL": "BGM音量",
    "LBL_SFX_VOL": "効果音",
    "LBL_UI_VOL": "UI音量",
    "LBL_LOOK_SENS": "カメラ感度",
    "LBL_INVERT_Y": "Y軸反転",
    "LBL_AIM_ASSIST": "ターゲット補助",
    "LBL_TEXT_SCALE": "文字サイズ",
    "LBL_REDUCED_MOTION": "視覚効果軽減",
    "LBL_HIGH_CONTRAST": "ハイコントラスト",
    "LBL_CAM_SHAKE": "画面振動",
    "LBL_PAUSED": "一時停止",
    "LBL_DEFEATED": "霊力枯渇",
    "LBL_NEW_RECORD": "新記録達成！",
    "LBL_EMPTY_BAG": "この分類にアイテムはありません。",
    "LBL_EMPTY_QUESTS": "該当する任務はありません。",
    "LBL_CREDITS_BODY": "AOIVerse v0.3.0\nGodot 4.8-stable (GL Compatibility · Jolt Physics)",
    "BOSS_TITLE": "聖域守護者",
    "ATMOS_DUSK": "天界の黄昏",
    "ATMOS_DAY": "翡翠の白昼",
    "ATMOS_STORM": "雷鳴の嵐夜",
    "HUD_SPRINT": "疾走",
    "HUD_JUMP": "跳躍",
    "HUD_DASH": "回避",
    "HUD_ATTACK": "斬撃",
    "HUD_HEAVY": "重撃",
    "HUD_FLIGHT": "御剣",
    "HUD_SKILL": "万剣",
    "HUD_ULTIMATE": "天剣",
    "HUD_LOCK": "ロック",
    "HUD_INTERACT": "調べる",
    "HUD_WAVE": "WAVE",
    "HUD_SCORE": "SCORE",
    "HUD_FLIGHT_ON": "御剣飛行中",
    "HUD_PERFECT_DODGE": "極限回避！ +25霊力",
    "HUD_POISE_BREAK": "護盾破壊！",
    "PHASE_WAIT": "聖域探索",
    "PHASE_WARMUP": "霊気収束...",
    "PHASE_ACTIVE": "試練戦闘中",
    "PHASE_POST": "試練終了",
    "CHAR_QINGYUN": "青雲剣修",
    "CHAR_QINGYUN_TITLE": "青雲剣宗",
    "CHAR_XUANMING": "玄冥影殺",
    "CHAR_XUANMING_TITLE": "玄冥夜閣",
    "WPN_QINGYUN_BLADE": "青雲霊剣",
    "WPN_QINGYUN_DESC": "蒼い剣気を放つ俊敏な霊剣。",
    "WPN_JADE_SKYBREAKER": "玉霄破軍",
    "WPN_JADE_SKYBREAKER_DESC": "敵の護盾を砕く黄金の大剣。",
    "ITEM_SPIRIT_JADE": "霊玉",
    "ITEM_SPIRIT_JADE_DESC": "境界突破に使用する霊気結晶。",
    "ITEM_HEALING_ELIXIR": "玉露丹",
    "ITEM_HEALING_ELIXIR_DESC": "HPを380、霊力を20回復する。",
    "ITEM_SWORD_MANUAL": "剣意古文書",
    "ITEM_SWORD_MANUAL_DESC": "聖域の宝箱から得た古の剣譜。",
    "QST_TRIAL_TITLE": "聖域の試練",
    "QST_TRIAL_DESC": "祭壇を起動し3ウェーブ生き残る。",
    "QST_TRIAL_OBJ": "ウェーブ撃破",
    "QST_PURGE_TITLE": "傀儡討伐",
    "QST_PURGE_DESC": "聖域の傀儡を撃破する。",
    "QST_PURGE_OBJ": "撃破数",
    "MSG_WAVE_START": "ウェーブ %d 出現！",
    "MSG_WAVE_CLEAR": "ウェーブ %d クリア！(+%d Gold)",
    "MSG_SAVE_OK": "セーブしました。",
    "MSG_SAVE_ERR": "セーブに失敗しました。",
    "MSG_DELETE_CONFIRM": "'%s' を削除しますか？",
    "MSG_DISCARD_CONFIRM": "%s を1個破棄しますか？",
    "MSG_EXIT_CONFIRM": "メインメニューに戻りますか？",
    "MSG_QUIT_CONFIRM": "ゲームを終了しますか？"
  },
  "ko": {
    "GAME_TITLE": "AOIVerse",
    "GAME_SUBTITLE": "천검 성역 · 오프라인 액션 RPG",
    "STATUS_OFFLINE_READY": "오프라인 플레이 준비 완료",
    "BTN_CONTINUE": "계속하기",
    "BTN_MAIN_MENU": "메인 메뉴",
    "BTN_PLAY": "플레이 / 저장",
    "BTN_SETTINGS": "설정",
    "BTN_CREDITS": "정보",
    "BTN_QUIT": "종료",
    "BTN_RESUME": "계속하기",
    "BTN_SAVE_NOW": "진행 저장",
    "BTN_RESTART": "다시 도전",
    "BTN_RETURN_MENU": "메인 메뉴로",
    "BTN_START_TRIAL": "시련 시작",
    "BTN_CONFIRM": "확인",
    "BTN_CANCEL": "취소",
    "BTN_CLOSE": "닫기",
    "BTN_CREATE_SLOT": "새 수행자",
    "BTN_LOAD_SLOT": "성역 입장",
    "BTN_RENAME": "이름 변경",
    "BTN_DELETE": "삭제",
    "BTN_BREAKTHROUGH": "경계 돌파",
    "BTN_USE": "사용",
    "BTN_EQUIP": "장착",
    "BTN_DISCARD": "버리기",
    "BTN_TRACK": "추적",
    "BTN_UNTRACK": "해제",
    "BTN_FAST_TRAVEL": "전송",
    "BTN_HUD_EDIT": "HUD 편집",
    "BTN_RESET_DEFAULTS": "초기화",
    "BTN_SAVE_LAYOUT": "배치 저장",
    "LBL_SAVES_TITLE": "로컬 저장 슬롯",
    "LBL_EMPTY_SLOT": "빈 슬롯",
    "LBL_CORRUPT_SLOT": "손상된 슬롯",
    "LBL_NO_SAVES": "저장된 슬롯이 없습니다. 새로 생성하세요.",
    "LBL_HUB_TITLE": "성역 허브",
    "LBL_CHARACTER": "수행자",
    "LBL_INVENTORY": "가방",
    "LBL_QUESTS": "임무 일지",
    "LBL_WORLD_MAP": "성역 지도",
    "LBL_REALM_LV": "경계 Lv.%d",
    "LBL_SETTINGS_TITLE": "시스템 설정",
    "LBL_GRAPHICS": "그래픽",
    "LBL_AUDIO": "오디오",
    "LBL_CONTROLS": "조작",
    "LBL_ACCESSIBILITY": "접근성",
    "LBL_LANGUAGE": "언어",
    "LBL_GRAPHICS_TIER": "그래픽 품질",
    "LBL_ATMOS_PRESET": "하늘 및 날씨",
    "LBL_MASTER_VOL": "전체 음량",
    "LBL_BGM_VOL": "배경음악",
    "LBL_SFX_VOL": "효과음",
    "LBL_UI_VOL": "UI 음량",
    "LBL_LOOK_SENS": "시점 감도",
    "LBL_INVERT_Y": "Y축 반전",
    "LBL_AIM_ASSIST": "조준 보정",
    "LBL_TEXT_SCALE": "글자 크기",
    "LBL_REDUCED_MOTION": "모션 감소",
    "LBL_HIGH_CONTRAST": "고대비 UI",
    "LBL_CAM_SHAKE": "화면 흔들림",
    "LBL_PAUSED": "일시 정지",
    "LBL_DEFEATED": "영혼 붕괴",
    "LBL_NEW_RECORD": "신기록 달성!",
    "LBL_EMPTY_BAG": "해당 분류에 아이템이 없습니다.",
    "LBL_EMPTY_QUESTS": "해당 임무가 없습니다.",
    "LBL_CREDITS_BODY": "AOIVerse v0.3.0\nGodot 4.8-stable (GL Compatibility · Jolt Physics)",
    "BOSS_TITLE": "성역 수호자",
    "ATMOS_DUSK": "선계 황혼",
    "ATMOS_DAY": "비취 백주",
    "ATMOS_STORM": "뇌우 폭풍",
    "HUD_SPRINT": "질주",
    "HUD_JUMP": "점프",
    "HUD_DASH": "회피",
    "HUD_ATTACK": "베기",
    "HUD_HEAVY": "강공격",
    "HUD_FLIGHT": "어검",
    "HUD_SKILL": "만검",
    "HUD_ULTIMATE": "천검",
    "HUD_LOCK": "고정",
    "HUD_INTERACT": "상호작용",
    "HUD_WAVE": "웨이브",
    "HUD_SCORE": "점수",
    "HUD_FLIGHT_ON": "어검비행 활성",
    "HUD_PERFECT_DODGE": "극한 회피! +25 영기",
    "HUD_POISE_BREAK": "보호막 파괴!",
    "PHASE_WAIT": "성역 탐색",
    "PHASE_WARMUP": "영기 응축...",
    "PHASE_ACTIVE": "시련 전투",
    "PHASE_POST": "종료",
    "CHAR_QINGYUN": "청운 검수",
    "CHAR_QINGYUN_TITLE": "청운 검종",
    "CHAR_XUANMING": "현명 영살",
    "CHAR_XUANMING_TITLE": "현명 야각",
    "WPN_QINGYUN_BLADE": "청운 영검",
    "WPN_QINGYUN_DESC": "푸른 검기를 쏘는 날렵한 영검.",
    "WPN_JADE_SKYBREAKER": "옥소 파군",
    "WPN_JADE_SKYBREAKER_DESC": "적의 보호막을 부수는 황금 대검.",
    "ITEM_SPIRIT_JADE": "영옥",
    "ITEM_SPIRIT_JADE_DESC": "경계 돌파에 필요한 영기 결정.",
    "ITEM_HEALING_ELIXIR": "옥로단",
    "ITEM_HEALING_ELIXIR_DESC": "체력 380 및 영기 20을 회복합니다.",
    "ITEM_SWORD_MANUAL": "검의 비급",
    "ITEM_SWORD_MANUAL_DESC": "성역 상자에서 얻은 고대 검보.",
    "QST_TRIAL_TITLE": "성역의 시련",
    "QST_TRIAL_DESC": "제단을 활성화하고 3웨이브를 돌파하세요.",
    "QST_TRIAL_OBJ": "시련 돌파",
    "QST_PURGE_TITLE": "괴뢰 토벌",
    "QST_PURGE_DESC": "성역을 배회하는 괴뢰를 처치하세요.",
    "QST_PURGE_OBJ": "처치 수",
    "MSG_WAVE_START": "웨이브 %d 시작!",
    "MSG_WAVE_CLEAR": "웨이브 %d 클리어! (+%d Gold)",
    "MSG_SAVE_OK": "로컬 슬롯에 저장되었습니다.",
    "MSG_SAVE_ERR": "저장에 실패했습니다.",
    "MSG_DELETE_CONFIRM": "'%s' 슬롯을 삭제하시겠습니까?",
    "MSG_DISCARD_CONFIRM": "%s 1개를 버리시겠습니까?",
    "MSG_EXIT_CONFIRM": "메인 메뉴로 돌아가시겠습니까?",
    "MSG_QUIT_CONFIRM": "게임을 종료하시겠습니까?"
  },
  "zh_CN": {
    "GAME_TITLE": "AOIVerse",
    "GAME_SUBTITLE": "天剑圣境 · 离线动作RPG",
    "STATUS_OFFLINE_READY": "离线本地模式就绪",
    "BTN_CONTINUE": "继续修行",
    "BTN_MAIN_MENU": "主菜单",
    "BTN_PLAY": "开始 / 存档",
    "BTN_SETTINGS": "系统设置",
    "BTN_CREDITS": "关于与声明",
    "BTN_QUIT": "退出游戏",
    "BTN_RESUME": "继续游戏",
    "BTN_SAVE_NOW": "立即存档",
    "BTN_RESTART": "重新试炼",
    "BTN_RETURN_MENU": "返回主菜单",
    "BTN_START_TRIAL": "开启试炼",
    "BTN_CONFIRM": "确认",
    "BTN_CANCEL": "取消",
    "BTN_CLOSE": "关闭",
    "BTN_CREATE_SLOT": "新建玉简",
    "BTN_LOAD_SLOT": "进入秘境",
    "BTN_RENAME": "重命名",
    "BTN_DELETE": "删除",
    "BTN_BREAKTHROUGH": "境界突破",
    "BTN_USE": "使用",
    "BTN_EQUIP": "装备",
    "BTN_DISCARD": "丢弃",
    "BTN_TRACK": "追踪",
    "BTN_UNTRACK": "取消追踪",
    "BTN_FAST_TRAVEL": "传送",
    "BTN_HUD_EDIT": "自定义HUD",
    "BTN_RESET_DEFAULTS": "恢复默认",
    "BTN_SAVE_LAYOUT": "保存布局",
    "LBL_SAVES_TITLE": "本地存档玉简",
    "LBL_EMPTY_SLOT": "空白玉简",
    "LBL_CORRUPT_SLOT": "存档损坏",
    "LBL_NO_SAVES": "暂无存档，请新建修士玉简。",
    "LBL_HUB_TITLE": "圣境中枢",
    "LBL_CHARACTER": "修士",
    "LBL_INVENTORY": "储物袋",
    "LBL_QUESTS": "道途任务",
    "LBL_WORLD_MAP": "秘境地图",
    "LBL_REALM_LV": "境界 第%d重",
    "LBL_SETTINGS_TITLE": "系统设置",
    "LBL_GRAPHICS": "画面",
    "LBL_AUDIO": "音频",
    "LBL_CONTROLS": "控制",
    "LBL_ACCESSIBILITY": "辅助功能",
    "LBL_LANGUAGE": "语言",
    "LBL_GRAPHICS_TIER": "画质预设",
    "LBL_ATMOS_PRESET": "天时气象",
    "LBL_MASTER_VOL": "主音量",
    "LBL_BGM_VOL": "背景音乐",
    "LBL_SFX_VOL": "音效音量",
    "LBL_UI_VOL": "界面音效",
    "LBL_LOOK_SENS": "视角灵敏度",
    "LBL_INVERT_Y": "反转Y轴",
    "LBL_AIM_ASSIST": "锁定辅助",
    "LBL_TEXT_SCALE": "界面字号",
    "LBL_REDUCED_MOTION": "减弱动画",
    "LBL_HIGH_CONTRAST": "高对比度",
    "LBL_CAM_SHAKE": "震屏强度",
    "LBL_PAUSED": "秘境暂停",
    "LBL_DEFEATED": "元神重创",
    "LBL_NEW_RECORD": "刷新纪录！",
    "LBL_EMPTY_BAG": "当前分类没有物品。",
    "LBL_EMPTY_QUESTS": "当前分类没有任务。",
    "LBL_CREDITS_BODY": "AOIVerse v0.3.0\n基于 Godot 4.8-stable (GL Compatibility · Jolt Physics) 构建",
    "BOSS_TITLE": "镇境巨擘",
    "ATMOS_DUSK": "仙穹暮霭",
    "ATMOS_DAY": "碧玉晴空",
    "ATMOS_STORM": "玄雷夜雨",
    "HUD_SPRINT": "疾行",
    "HUD_JUMP": "跳跃",
    "HUD_DASH": "闪避",
    "HUD_ATTACK": "斩击",
    "HUD_HEAVY": "重击",
    "HUD_FLIGHT": "御剑",
    "HUD_SKILL": "万剑",
    "HUD_ULTIMATE": "天剑",
    "HUD_LOCK": "锁定",
    "HUD_INTERACT": "交互",
    "HUD_WAVE": "波次",
    "HUD_SCORE": "积分",
    "HUD_FLIGHT_ON": "御剑飞行中",
    "HUD_PERFECT_DODGE": "极限闪避！+25灵力",
    "HUD_POISE_BREAK": "护盾击破！",
    "PHASE_WAIT": "秘境探索",
    "PHASE_WARMUP": "聚气中...",
    "PHASE_ACTIVE": "试炼激战",
    "PHASE_POST": "试炼结束",
    "CHAR_QINGYUN": "青云剑修",
    "CHAR_QINGYUN_TITLE": "青云剑宗",
    "CHAR_XUANMING": "玄冥影煞",
    "CHAR_XUANMING_TITLE": "玄冥夜阁",
    "WPN_QINGYUN_BLADE": "青云灵剑",
    "WPN_QINGYUN_DESC": "轻灵迅捷、挥洒青云剑气的仙剑。",
    "WPN_JADE_SKYBREAKER": "玉霄破军",
    "WPN_JADE_SKYBREAKER_DESC": "沉重霸道、击碎护盾的玄金重剑。",
    "ITEM_SPIRIT_JADE": "灵玉",
    "ITEM_SPIRIT_JADE_DESC": "用于境界突破的灵气结晶。",
    "ITEM_HEALING_ELIXIR": "玉露丹",
    "ITEM_HEALING_ELIXIR_DESC": "立即恢复380生命值与20灵力。",
    "ITEM_SWORD_MANUAL": "剑意秘籍",
    "ITEM_SWORD_MANUAL_DESC": "开启秘境宝箱获得的古剑谱。",
    "QST_TRIAL_TITLE": "秘境试炼",
    "QST_TRIAL_DESC": "开启祭坛并通过3波傀儡试炼。",
    "QST_TRIAL_OBJ": "通过波次",
    "QST_PURGE_TITLE": "清剿傀儡",
    "QST_PURGE_DESC": "击败秘境中游荡的失控傀儡。",
    "QST_PURGE_OBJ": "已击败傀儡",
    "MSG_WAVE_START": "第 %d 波傀儡来袭！",
    "MSG_WAVE_CLEAR": "通关第 %d 波！(+%d 金币)",
    "MSG_SAVE_OK": "进度已保存至本地玉简。",
    "MSG_SAVE_ERR": "保存失败，请检查存储空间。",
    "MSG_DELETE_CONFIRM": "删除存档 '%s'？所有本地进度将丢失。",
    "MSG_DISCARD_CONFIRM": "丢弃 1x %s？",
    "MSG_EXIT_CONFIRM": "返回主菜单？未保存进度可能会丢失。",
    "MSG_QUIT_CONFIRM": "退出 AOIVerse？"
  }
}
```

**res://boot/boot.tscn**
```ini
[gd_scene load_steps=2 format=3]

[ext_resource type="Script" path="res://boot/boot.gd" id="1_boot"]

[node name="Boot" type="Control"]
layout_mode = 3
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
grow_horizontal = 2
grow_vertical = 2
script = ExtResource("1_boot")

[node name="Bg" type="ColorRect" parent="."]
layout_mode = 1
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
grow_horizontal = 2
grow_vertical = 2
color = Color(0.04, 0.05, 0.08, 1)

[node name="Center" type="VBoxContainer" parent="."]
layout_mode = 1
anchors_preset = 8
anchor_left = 0.5
anchor_top = 0.5
anchor_right = 0.5
anchor_bottom = 0.5
offset_left = -240.0
offset_top = -48.0
offset_right = 240.0
offset_bottom = 48.0
grow_horizontal = 2
grow_vertical = 2
alignment = 1

[node name="TitleLabel" type="Label" parent="Center"]
layout_mode = 2
theme_override_colors/font_color = Color(0.95, 0.84, 0.48, 1)
theme_override_font_sizes/font_size = 44
text = "AOIVERSE"
horizontal_alignment = 1

[node name="StatusLabel" type="Label" parent="Center"]
unique_name_in_owner = true
layout_mode = 2
text = "Mounting sanctum..."
horizontal_alignment = 1

[node name="VersionLabel" type="Label" parent="."]
unique_name_in_owner = true
layout_mode = 1
anchors_preset = 3
anchor_left = 1.0
anchor_top = 1.0
anchor_right = 1.0
anchor_bottom = 1.0
offset_left = -200.0
offset_top = -44.0
offset_right = -24.0
offset_bottom = -16.0
grow_horizontal = 0
grow_vertical = 0
text = "v0.3.0"
horizontal_alignment = 2
```

**res://boot/boot.gd**
```gdscript
extends Control
## AOIVerse offline-first bootloader entering Title Screen over Lobby backdrop.

const TITLE_WORLD_PATH: String = "res://content/worlds/lobby.tscn"
const PRELOAD_LIST: PackedStringArray = [
	"res://content/ui/title_ui.tscn",
	"res://content/ui/main_menu_ui.tscn",
	"res://content/ui/save_select_ui.tscn",
	"res://content/ui/match_ui.tscn",
	"res://content/ui/hub_ui.tscn",
	"res://content/ui/settings_ui.tscn",
	"res://content/ui/pause_ui.tscn",
	"res://content/ui/confirm_ui.tscn",
	"res://content/prefabs/player_pawn.tscn",
	"res://content/prefabs/enemy_sentinel.tscn",
]

@onready var _status: Label = %StatusLabel
@onready var _ver: Label = %VersionLabel


func _ready() -> void:
	var ver: String = str(ProjectSettings.get_setting("application/config/version", "0.3.0"))
	_ver.text = "v%s" % ver
	_start_boot()


func _start_boot() -> void:
	_status.text = "Mounting local resources..."
	await get_tree().process_frame
	if not is_instance_valid(self):
		return

	AOIApp.assets.mount_local_packs()
	_status.text = "Warming shaders & UI..."
	AOIApp.assets.preload_resources(PRELOAD_LIST)

	await get_tree().create_timer(0.06).timeout
	if not is_instance_valid(self):
		return

	var _ok: bool = AOIApp.flow.go(AOIFlow.Phase.TITLE)
	AOIApp.scene.go_to(TITLE_WORLD_PATH)
```

**res://boot/aoi_app.gd**
```gdscript
extends Node
## Single Autoload root managing AOI core services, UI stack, domain services, and Android Back priority.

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
var ui: AOIUI = null
var scene: AOIScene = null
var inventory: InventorySvc = null
var quests: QuestSvc = null

var back_handler: Callable = Callable()


func _ready() -> void:
	process_mode = Node.PROCESS_MODE_ALWAYS
	_boot()
	var ver: String = str(Engine.get_version_info().get("string", "4.8"))
	logger.info("AOIEngine", "Booted AOIVerse (Godot %s | Jolt | Offline)" % ver)


func _process(delta: float) -> void:
	registry.tick_all(delta)


func _unhandled_input(event: InputEvent) -> void:
	if event.is_action_pressed("ui_cancel"):
		if handle_back_action():
			get_viewport().set_input_as_handled()


func _notification(what: int) -> void:
	match what:
		NOTIFICATION_WM_GO_BACK_REQUEST:
			var _handled: bool = handle_back_action()
		NOTIFICATION_APPLICATION_PAUSED, NOTIFICATION_APPLICATION_FOCUS_OUT:
			if save != null:
				save.flush_dirty()
			if logger != null:
				logger.flush_file()
		NOTIFICATION_WM_CLOSE_REQUEST:
			if save != null:
				save.flush_dirty()
			registry.stop_all()


func handle_back_action() -> bool:
	if ui != null and ui.pop_window():
		return true
	if back_handler.is_valid():
		var res_v: Variant = back_handler.call()
		if res_v is bool:
			var ok: bool = res_v
			if ok:
				return true
	return false


func _boot() -> void:
	data.load_all()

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

	ui = AOIUI.new()
	ui.bind(logger)
	var _s7: AOIService = registry.add(AOIUI, ui, self)

	scene = AOIScene.new()
	scene.bind(logger, ui)
	var _s8: AOIService = registry.add(AOIScene, scene, self)

	inventory = InventorySvc.new()
	inventory.bind(save, data)
	var _s9: AOIService = registry.add(InventorySvc, inventory, self)

	quests = QuestSvc.new()
	quests.bind(save, data, inventory)
	var _s10: AOIService = registry.add(QuestSvc, quests, self)
```

**res://aoi/core/flow.gd**
```gdscript
class_name AOIFlow
extends RefCounted
## Application-level gameloop state machine: BOOT -> TITLE -> MAIN_MENU -> SAVE_SELECT -> LOADING -> GAMEPLAY.

signal phase_changed(prev_phase: Phase, next_phase: Phase)

enum Phase {
	BOOT,
	TITLE,
	MAIN_MENU,
	SAVE_SELECT,
	LOADING,
	GAMEPLAY,
}

var current: Phase = Phase.BOOT


func can_go(next_phase: Phase) -> bool:
	if next_phase == current:
		return true
	match current:
		Phase.BOOT:
			return next_phase == Phase.TITLE or next_phase == Phase.GAMEPLAY
		Phase.TITLE:
			return next_phase == Phase.MAIN_MENU or next_phase == Phase.LOADING
		Phase.MAIN_MENU:
			return next_phase == Phase.TITLE or next_phase == Phase.SAVE_SELECT or next_phase == Phase.LOADING
		Phase.SAVE_SELECT:
			return next_phase == Phase.MAIN_MENU or next_phase == Phase.LOADING
		Phase.LOADING:
			return next_phase == Phase.GAMEPLAY or next_phase == Phase.MAIN_MENU or next_phase == Phase.TITLE
		Phase.GAMEPLAY:
			return next_phase == Phase.LOADING or next_phase == Phase.MAIN_MENU or next_phase == Phase.TITLE
		_:
			return false


func go(next_phase: Phase) -> bool:
	if next_phase == current:
		return true
	if not can_go(next_phase):
		push_warning("[AOIFlow] Invalid transition: %s -> %s" % [
			Phase.keys()[int(current)],
			Phase.keys()[int(next_phase)],
		])
		return false
	var prev: Phase = current
	current = next_phase
	phase_changed.emit(prev, next_phase)
	return true
```

**res://aoi/core/log.gd**
```gdscript
class_name AOILog
extends AOIService
## Structured logger, local session file writer, and performance snapshot.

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

const MAX_LINES: int = 256
const LOG_DIR: String = "user://logs/"
const LOG_PATH: String = "user://logs/aoiverse_latest.log"

var min_level: Level = Level.DEBUG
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
	_write(Level.WARN, tag, msg)


func error(tag: String, msg: String) -> void:
	_write(Level.ERROR, tag, msg)


func flush_file() -> void:
	if _file != null:
		_file.flush()


func snap() -> PerfSnap:
	var s: PerfSnap = PerfSnap.new()
	s.fps = int(Engine.get_frames_per_second())
	s.mem_mb = Performance.get_monitor(Performance.MEMORY_STATIC) / 1048576.0
	s.draw_calls = int(Performance.get_monitor(Performance.RENDER_TOTAL_DRAW_CALLS_IN_FRAME))
	return s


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

**res://aoi/core/config.gd**
```gdscript
class_name AOIConfig
extends AOIService
## Versioned local settings service: Graphics, Audio, Controls, Accessibility, HUD Layout, and Locale.

signal tier_changed(new_tier: Tier)
signal setting_changed(sec: String, key: String, val: Variant)
signal accessibility_changed
signal hud_layout_changed
signal save_failed(msg: String)

enum Tier {
	LOW,
	MEDIUM,
	HIGH,
	ULTRA,
}

const CFG_PATH: String = "user://settings.cfg"
const GAME_CFG_PATH: String = "res://data/tables/game_cfg.tres"
const SCHEMA_VER: int = 2

var tier: Tier = Tier.HIGH
var game_cfg: GameCfg = null
var _cfg: ConfigFile = ConfigFile.new()
var _log: AOILog = null


func bind(log_svc: AOILog) -> void:
	_log = log_svc


func _on_init() -> void:
	DisplayServer.screen_set_keep_on(true)
	RenderingServer.set_default_clear_color(Color(0.04, 0.05, 0.08, 1.0))
	_load_game_cfg()

	var err: Error = _cfg.load(CFG_PATH)
	if err != OK:
		_write_defaults()
	elif get_int("meta", "schema_ver", 0) < SCHEMA_VER:
		_migrate()

	var saved_tier: int = get_int("graphics", "tier", int(_auto_tier()))
	apply_tier(clampi(saved_tier, Tier.LOW, Tier.ULTRA) as Tier, false)
	apply_accessibility_theme()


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
		var b: bool = raw
		return b
	return str(raw).to_lower() == "true" or str(raw) == "1"


func get_str(sec: String, key: String, fallback: String = "") -> String:
	var raw: Variant = _cfg.get_value(sec, key, fallback)
	return fallback if raw == null else str(raw)


func get_vec2(sec: String, key: String, fallback: Vector2 = Vector2.ZERO) -> Vector2:
	var raw: Variant = _cfg.get_value(sec, key, fallback)
	if raw is Vector2:
		var v: Vector2 = raw
		return v
	return fallback


func set_val(sec: String, key: String, val: Variant, save_now: bool = true) -> void:
	_cfg.set_value(sec, key, val)
	setting_changed.emit(sec, key, val)
	if sec == "accessibility":
		apply_accessibility_theme()
		accessibility_changed.emit()
	elif sec == "hud":
		hud_layout_changed.emit()
	if save_now:
		flush()


func flush() -> void:
	var err: Error = _cfg.save(CFG_PATH)
	if err != OK:
		if _log != null:
			_log.error("AOIConfig", "Save failed (%d)" % err)
		save_failed.emit(tr("MSG_SAVE_ERR"))


func apply_tier(next_tier: Tier, persist: bool = true) -> void:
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

	if persist:
		set_val("graphics", "tier", int(next_tier), true)
	tier_changed.emit(next_tier)


func apply_accessibility_theme() -> void:
	var th: Theme = ThemeDB.get_project_theme()
	if th != null:
		var text_sc: float = clampf(get_float("accessibility", "text_scale", 1.0), 0.85, 1.3)
		var high_c: bool = get_bool("accessibility", "high_contrast", false)
		AOITokens.apply_accessibility(th, text_sc, high_c)


func reset_hud_layout() -> void:
	_cfg.set_value("hud", "preset", 0)
	_cfg.set_value("hud", "scale", 1.0)
	_cfg.set_value("hud", "opacity", 0.92)
	_cfg.set_value("hud", "joypad_offset", Vector2.ZERO)
	_cfg.set_value("hud", "actions_offset", Vector2.ZERO)
	_cfg.set_value("hud", "radar_offset", Vector2.ZERO)
	_cfg.set_value("hud", "quest_offset", Vector2.ZERO)
	flush()
	hud_layout_changed.emit()


func reset_all_defaults() -> void:
	_write_defaults()
	apply_tier(_auto_tier(), false)
	apply_accessibility_theme()
	accessibility_changed.emit()
	hud_layout_changed.emit()


func _load_game_cfg() -> void:
	if ResourceLoader.exists(GAME_CFG_PATH):
		var res: Resource = ResourceLoader.load(GAME_CFG_PATH)
		if res is GameCfg:
			game_cfg = res as GameCfg
			return
	game_cfg = GameCfg.new()


func _auto_tier() -> Tier:
	return Tier.MEDIUM if OS.get_processor_count() <= 4 else Tier.HIGH


func _migrate() -> void:
	if not _cfg.has_section_key("audio", "ui"):
		_cfg.set_value("audio", "ui", 0.9)
	if not _cfg.has_section_key("accessibility", "text_scale"):
		_cfg.set_value("accessibility", "text_scale", 1.0)
	if not _cfg.has_section_key("accessibility", "reduced_motion"):
		_cfg.set_value("accessibility", "reduced_motion", false)
	if not _cfg.has_section_key("accessibility", "high_contrast"):
		_cfg.set_value("accessibility", "high_contrast", false)
	if not _cfg.has_section_key("accessibility", "cam_shake"):
		_cfg.set_value("accessibility", "cam_shake", 1.0)
	if not _cfg.has_section_key("hud", "scale"):
		reset_hud_layout()
	_cfg.set_value("meta", "schema_ver", SCHEMA_VER)
	flush()


func _write_defaults() -> void:
	_cfg.set_value("meta", "schema_ver", SCHEMA_VER)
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
	_cfg.set_value("accessibility", "text_scale", 1.0)
	_cfg.set_value("accessibility", "reduced_motion", false)
	_cfg.set_value("accessibility", "high_contrast", false)
	_cfg.set_value("accessibility", "cam_shake", 1.0)
	_cfg.set_value("hud", "preset", 0)
	_cfg.set_value("hud", "scale", 1.0)
	_cfg.set_value("hud", "opacity", 0.92)
	_cfg.set_value("hud", "joypad_offset", Vector2.ZERO)
	_cfg.set_value("hud", "actions_offset", Vector2.ZERO)
	_cfg.set_value("hud", "radar_offset", Vector2.ZERO)
	_cfg.set_value("hud", "quest_offset", Vector2.ZERO)
	flush()
```

**res://aoi/core/save.gd**
```gdscript
class_name AOISave
extends AOIService
## Multi-slot atomic encrypted local save persistence with SHA-256 verification and backup rotation.

signal profile_updated
signal save_completed(ok: bool, slot_idx: int)

class SlotMeta extends RefCounted:
	var slot: int = 0
	var exists: bool = false
	var corrupted: bool = false
	var slot_name: String = ""
	var char_id: StringName = &"char_qingyun"
	var realm_lv: int = 1
	var best_wave: int = 0
	var best_score: int = 0
	var gold: int = 0
	var updated_at: float = 0.0

const MAX_SLOTS: int = 3
const SAVE_PATH_FMT: String = "user://aoiverse_slot_%d.dat"
const BAK_PATH_FMT: String = "user://aoiverse_slot_%d.bak"
const TMP_PATH_FMT: String = "user://aoiverse_slot_%d.tmp"
const SCHEMA_VER: int = 4
const LOCAL_KEY: String = "AOIVERSE_LOCAL_SAVE_KEY_V4"

var _log: AOILog = null
var _data: Dictionary[String, Variant] = {}
var _dirty: bool = false
var _active_slot: int = -1


func bind(log_svc: AOILog) -> void:
	_log = log_svc


func get_active_slot() -> int:
	return _active_slot


func has_any_valid_save() -> bool:
	for s: int in MAX_SLOTS:
		var m: SlotMeta = inspect_slot(s)
		if m.exists and not m.corrupted:
			return true
	return false


func get_latest_valid_slot() -> int:
	var best_slot: int = -1
	var best_ts: float = -1.0
	for s: int in MAX_SLOTS:
		var m: SlotMeta = inspect_slot(s)
		if m.exists and not m.corrupted and m.updated_at >= best_ts:
			best_ts = m.updated_at
			best_slot = s
	return best_slot


func inspect_slot(slot: int) -> SlotMeta:
	var m: SlotMeta = SlotMeta.new()
	m.slot = slot
	var primary: String = SAVE_PATH_FMT % slot
	var backup: String = BAK_PATH_FMT % slot
	if not FileAccess.file_exists(primary) and not FileAccess.file_exists(backup):
		m.exists = false
		return m

	m.exists = true
	var parsed: Dictionary[String, Variant] = _try_read_encrypted(primary)
	if parsed.is_empty() and FileAccess.file_exists(backup):
		parsed = _try_read_encrypted(backup)
	if parsed.is_empty():
		m.corrupted = true
		return m

	var d: Dictionary[String, Variant] = _migrate(parsed)
	m.slot_name = str(d.get("slot_name", "Cultivator %d" % (slot + 1)))
	m.char_id = StringName(str(d.get("char_id", "char_qingyun")))
	m.realm_lv = maxi(1, str(d.get("realm_lv", 1)).to_int())
	m.best_wave = maxi(0, str(d.get("best_wave", 0)).to_int())
	m.best_score = maxi(0, str(d.get("best_score", 0)).to_int())
	m.updated_at = str(d.get("updated_at", 0.0)).to_float()
	var cur_raw: Variant = d.get("currencies", null)
	if cur_raw is Dictionary:
		var cur_map: Dictionary = cur_raw
		m.gold = maxi(0, str(cur_map.get("gold", 0)).to_int())
	return m


func create_slot(slot: int, custom_name: String) -> bool:
	_active_slot = clampi(slot, 0, MAX_SLOTS - 1)
	_data = _default_profile(_active_slot, custom_name)
	return save_slot(_active_slot)


func load_slot(slot: int) -> bool:
	var target: int = clampi(slot, 0, MAX_SLOTS - 1)
	var primary: String = SAVE_PATH_FMT % target
	var backup: String = BAK_PATH_FMT % target
	if not FileAccess.file_exists(primary) and not FileAccess.file_exists(backup):
		return false

	var parsed: Dictionary[String, Variant] = _try_read_encrypted(primary)
	if parsed.is_empty() and FileAccess.file_exists(backup):
		if _log != null:
			_log.warn("AOISave", "Primary corrupt, restoring backup slot %d" % target)
		parsed = _try_read_encrypted(backup)
	if parsed.is_empty():
		return false

	_active_slot = target
	_data = _migrate(parsed)
	_dirty = false
	profile_updated.emit()
	return true


func rename_slot(slot: int, new_name: String) -> bool:
	var clean: String = new_name.strip_edges().left(24)
	if clean.is_empty():
		return false
	var was_active: int = _active_slot
	var saved_data: Dictionary[String, Variant] = _data.duplicate(true)
	if not load_slot(slot):
		return false
	_data["slot_name"] = clean
	var ok: bool = save_slot(slot)
	if was_active >= 0 and was_active != slot:
		_active_slot = was_active
		_data = saved_data
	return ok


func delete_slot(slot: int) -> bool:
	var target: int = clampi(slot, 0, MAX_SLOTS - 1)
	for path: String in [SAVE_PATH_FMT % target, BAK_PATH_FMT % target, TMP_PATH_FMT % target]:
		if FileAccess.file_exists(path):
			var err: Error = DirAccess.remove_absolute(path)
			if err != OK:
				return false
	if _active_slot == target:
		_active_slot = -1
		_data.clear()
		_dirty = false
	profile_updated.emit()
	return true


func save_slot(slot: int = -1) -> bool:
	var target: int = _active_slot if slot < 0 else clampi(slot, 0, MAX_SLOTS - 1)
	if target < 0 or _data.is_empty():
		save_completed.emit(false, target)
		return false

	_active_slot = target
	var primary: String = SAVE_PATH_FMT % target
	var backup: String = BAK_PATH_FMT % target
	var tmp_path: String = TMP_PATH_FMT % target

	_data["updated_at"] = Time.get_unix_time_from_system()
	var payload_json: String = JSON.stringify(_data)
	var envelope: Dictionary[String, String] = {
		"sha256": payload_json.sha256_text(),
		"payload": payload_json,
	}

	var file: FileAccess = FileAccess.open_encrypted_with_pass(tmp_path, FileAccess.WRITE, LOCAL_KEY)
	if file == null:
		if _log != null:
			_log.error("AOISave", "Write temp failed slot %d" % target)
		save_completed.emit(false, target)
		return false

	var ok: bool = file.store_string(JSON.stringify(envelope))
	file.close()
	if not ok:
		save_completed.emit(false, target)
		return false

	if FileAccess.file_exists(primary):
		var _cp_err: Error = DirAccess.copy_absolute(primary, backup)
	var mv_err: Error = DirAccess.rename_absolute(tmp_path, primary)
	if mv_err != OK:
		if _log != null:
			_log.error("AOISave", "Atomic rename failed (%d)" % mv_err)
		save_completed.emit(false, target)
		return false

	_dirty = false
	profile_updated.emit()
	save_completed.emit(true, target)
	return true


func flush_dirty() -> void:
	if _dirty and _active_slot >= 0:
		var _ok: bool = save_slot(_active_slot)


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
	return StringName(str(_data.get("weapon_id", "wpn_qingyun_blade")))


func set_weapon_id(wid: StringName) -> void:
	_data["weapon_id"] = String(wid)
	mark_dirty()
	profile_updated.emit()


func get_realm_lv() -> int:
	var s: String = str(_data.get("realm_lv", 1))
	return maxi(1, s.to_int() if s.is_valid_int() else 1)


func set_realm_lv(lv: int) -> void:
	_data["realm_lv"] = maxi(1, lv)
	mark_dirty()
	profile_updated.emit()


func get_currency(cid: String) -> int:
	var raw: Variant = _data.get("currencies", null)
	if raw is Dictionary:
		var cur_map: Dictionary = raw
		var s: String = str(cur_map.get(cid, 0))
		return maxi(0, s.to_int() if s.is_valid_int() else 0)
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
	_data["best_score"] = maxi(get_stat_int("best_score", 0), score)
	_data["best_wave"] = maxi(get_stat_int("best_wave", 0), wave)
	_data["total_kills"] = get_stat_int("total_kills", 0) + maxi(0, kills)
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
	if outer.has("sha256") and outer.has("payload"):
		var payload_str: String = str(outer.get("payload", ""))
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


func _default_profile(slot: int, custom_name: String) -> Dictionary[String, Variant]:
	var now: float = Time.get_unix_time_from_system()
	var clean_name: String = custom_name.strip_edges().left(24)
	if clean_name.is_empty():
		clean_name = "Cultivator %d" % (slot + 1)

	var currencies: Dictionary[String, int] = {"gold": 300}
	var inv: Dictionary[String, int] = {
		"item_healing_elixir": 3,
		"item_spirit_jade": 2,
	}
	var q_prog: Dictionary[String, int] = {
		"quest_construct_purge": 0,
		"quest_sanctum_trial": 0,
	}
	var q_done: Dictionary[String, bool] = {}

	var profile: Dictionary[String, Variant] = {}
	profile["schema_ver"] = SCHEMA_VER
	profile["slot_name"] = clean_name
	profile["currencies"] = currencies
	profile["char_id"] = "char_qingyun"
	profile["weapon_id"] = "wpn_qingyun_blade"
	profile["realm_lv"] = 1
	profile["inventory"] = inv
	profile["quest_progress"] = q_prog
	profile["quest_completed"] = q_done
	profile["tracked_quest"] = "quest_construct_purge"
	profile["best_score"] = 0
	profile["best_wave"] = 0
	profile["total_kills"] = 0
	profile["created_at"] = now
	profile["updated_at"] = now
	return profile


func _migrate(d: Dictionary[String, Variant]) -> Dictionary[String, Variant]:
	var ver_s: String = str(d.get("schema_ver", 0))
	var v: int = ver_s.to_int() if ver_s.is_valid_int() else 0
	if v < 4:
		if not d.has("slot_name"):
			d["slot_name"] = "Cultivator"
		if str(d.get("weapon_id", "")) == "wpn_spirit_repeater" or not d.has("weapon_id"):
			d["weapon_id"] = "wpn_qingyun_blade"
		if not d.has("realm_lv"):
			d["realm_lv"] = 1
		if not d.has("inventory"):
			d["inventory"] = {"item_healing_elixir": 3, "item_spirit_jade": 2}
		if not d.has("quest_progress"):
			d["quest_progress"] = {"quest_construct_purge": 0, "quest_sanctum_trial": 0}
		if not d.has("quest_completed"):
			d["quest_completed"] = {}
		if not d.has("tracked_quest"):
			d["tracked_quest"] = "quest_construct_purge"
		d["schema_ver"] = SCHEMA_VER
	return d
```

**res://aoi/core/locale.gd**
```gdscript
class_name AOILocale
extends AOIService
## Offline localization loader parsing strings.json into TranslationServer.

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
	var saved: String = _cfg.get_str("locale", "lang", "en") if _cfg != null else "en"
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
		_cfg.set_val("locale", "lang", target, true)
	locale_changed.emit(target)
```

**res://aoi/core/assets.gd**
```gdscript
class_name AOIAssets
extends AOIService
## Offline-first local resource caching and optional DLC .pck patch mounting.

signal patch_progress(progress: float, status: String)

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
	if dir == null or dir.list_dir_begin() != OK:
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
```

**res://aoi/core/audio.gd**
```gdscript
class_name AOIAudio
extends AOIService
## AudioServer bus routing, Godot 4.8 Theme sound bindings, and Xianxia synthesized SFX bank.

const SFX_POOL_SIZE: int = 16
const SFX_3D_POOL_SIZE: int = 12
const UI_POOL_SIZE: int = 4
const MIX_RATE: int = 22050

var _cfg: AOIConfig = null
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
	_bind_theme_sounds()
	_sync_volumes()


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


func play_sfx_3d_id(cue_id: StringName, world_pos: Vector3, jitter: float = 0.08, vol_db: float = -3.0) -> void:
	if _sfx_3d.is_empty() or not _synth.has(cue_id):
		return
	var p3: AudioStreamPlayer3D = _sfx_3d[_cursor_3d]
	_cursor_3d = (_cursor_3d + 1) % _sfx_3d.size()
	p3.global_position = world_pos
	p3.stream = _synth[cue_id]
	p3.volume_db = vol_db
	p3.pitch_scale = 1.0 + randf_range(-jitter, jitter)
	p3.play()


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


func _bind_theme_sounds() -> void:
	var proj_theme: Theme = ThemeDB.get_project_theme()
	if proj_theme == null:
		return
	if _synth.has(&"ui_click"):
		proj_theme.set_sound(&"pressed_sound", &"Button", _synth[&"ui_click"])
		proj_theme.set_sound(&"pressed_sound", &"CheckButton", _synth[&"ui_click"])
	if _synth.has(&"ui_hover"):
		proj_theme.set_sound(&"hover_sound", &"Button", _synth[&"ui_hover"])
	if _synth.has(&"ui_disabled"):
		proj_theme.set_sound(&"pressed_disabled_sound", &"Button", _synth[&"ui_disabled"])


func _build_synth_bank() -> void:
	_synth[&"ui_click"] = _gen_tone(780.0, 520.0, 0.05, 0.22, false)
	_synth[&"ui_hover"] = _gen_tone(620.0, 680.0, 0.03, 0.08, false)
	_synth[&"ui_disabled"] = _gen_tone(240.0, 160.0, 0.06, 0.16, false)
	_synth[&"sword_slash"] = _gen_tone(720.0, 210.0, 0.14, 0.34, true)
	_synth[&"sword_heavy"] = _gen_tone(460.0, 120.0, 0.22, 0.38, true)
	_synth[&"qi_wave"] = _gen_tone(960.0, 380.0, 0.16, 0.30, false)
	_synth[&"hit_body"] = _gen_tone(320.0, 110.0, 0.075, 0.36, true)
	_synth[&"hit_crit"] = _gen_tone(1280.0, 880.0, 0.14, 0.42, false)
	_synth[&"perfect_dodge"] = _gen_tone(1480.0, 1980.0, 0.22, 0.36, false)
	_synth[&"poise_break"] = _gen_tone(540.0, 140.0, 0.28, 0.42, true)
	_synth[&"dash"] = _gen_tone(460.0, 160.0, 0.14, 0.28, true)
	_synth[&"jump"] = _gen_tone(240.0, 460.0, 0.11, 0.24, false)
	_synth[&"skill"] = _gen_tone(880.0, 1560.0, 0.26, 0.36, false)
	_synth[&"ultimate"] = _gen_tone(160.0, 920.0, 0.42, 0.42, true)
	_synth[&"defeat"] = _gen_tone(420.0, 95.0, 0.28, 0.40, true)
	_synth[&"wave_clear"] = _gen_tone(523.0, 1046.0, 0.28, 0.34, false)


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

**res://aoi/core/scene.gd**
```gdscript
class_name AOIScene
extends AOIService
## Threaded async scene switcher with Loading overlay, progress reporting, and failure handling.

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
		var reduced: bool = AOIApp.config != null and AOIApp.config.get_bool("accessibility", "reduced_motion", false)
		if reduced:
			ov_ref.queue_free()
		else:
			var tw: Tween = ov_ref.create_tween()
			var _p: PropertyTweener = tw.tween_property(ov_ref, "modulate:a", 0.0, 0.20)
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

**res://aoi/ui/tokens.gd**
```gdscript
class_name AOITokens
extends RefCounted
## Centralized Design System tokens for color, rarity, typography scaling, and high-contrast modes.

const COL_TEXT_PRIMARY: Color = Color(0.95, 0.94, 0.90, 1.0)
const COL_TEXT_SECONDARY: Color = Color(0.76, 0.80, 0.86, 1.0)
const COL_ACCENT_GOLD: Color = Color(0.96, 0.82, 0.44, 1.0)
const COL_ACCENT_JADE: Color = Color(0.38, 0.92, 0.86, 1.0)
const COL_DANGER: Color = Color(0.98, 0.36, 0.34, 1.0)
const COL_SUCCESS: Color = Color(0.38, 0.92, 0.58, 1.0)

const TOUCH_MIN_SIZE: Vector2 = Vector2(56.0, 56.0)
const MOTION_FAST: float = 0.14


static func rarity_color(r: ItemData.Rarity) -> Color:
	match r:
		ItemData.Rarity.UNCOMMON:
			return Color(0.36, 0.86, 0.54, 1.0)
		ItemData.Rarity.RARE:
			return Color(0.38, 0.78, 1.0, 1.0)
		ItemData.Rarity.EPIC:
			return Color(0.78, 0.46, 1.0, 1.0)
		ItemData.Rarity.LEGENDARY:
			return Color(1.0, 0.78, 0.28, 1.0)
		_:
			return Color(0.72, 0.74, 0.78, 1.0)


static func rarity_tag(r: ItemData.Rarity) -> String:
	match r:
		ItemData.Rarity.UNCOMMON:
			return "II"
		ItemData.Rarity.RARE:
			return "III"
		ItemData.Rarity.EPIC:
			return "IV"
		ItemData.Rarity.LEGENDARY:
			return "V"
		_:
			return "I"


static func apply_accessibility(theme: Theme, text_scale: float, high_contrast: bool) -> void:
	if theme == null:
		return
	theme.default_font_size = clampi(int(roundf(20.0 * text_scale)), 16, 28)

	var sb_panel: StyleBox = theme.get_stylebox(&"panel", &"PanelContainer")
	if sb_panel is StyleBoxFlat:
		var flat: StyleBoxFlat = sb_panel as StyleBoxFlat
		flat.bg_color = Color(0.02, 0.03, 0.05, 0.97) if high_contrast else Color(0.06, 0.08, 0.13, 0.90)
		flat.border_color = Color(1.0, 0.92, 0.55, 1.0) if high_contrast else Color(0.78, 0.65, 0.38, 0.72)

	var sb_btn: StyleBox = theme.get_stylebox(&"normal", &"Button")
	if sb_btn is StyleBoxFlat:
		var flat_b: StyleBoxFlat = sb_btn as StyleBoxFlat
		flat_b.bg_color = Color(0.04, 0.06, 0.10, 0.98) if high_contrast else Color(0.09, 0.13, 0.20, 0.90)
		flat_b.border_color = Color(1.0, 0.92, 0.55, 1.0) if high_contrast else Color(0.76, 0.62, 0.35, 0.78)
```

**res://aoi/ui/ui_view.gd**
```gdscript
class_name UIView
extends Control
## Base panel/screen contract managed by AOIUI with Reduced Motion awareness.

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
	var reduced: bool = AOIApp.config != null and AOIApp.config.get_bool("accessibility", "reduced_motion", false)
	if not animate_open or reduced:
		modulate.a = 1.0
		return
	modulate.a = 0.0
	var tw: Tween = create_tween()
	var _p: PropertyTweener = tw.tween_property(self, "modulate:a", 1.0, AOITokens.MOTION_FAST)


func close() -> void:
	close_requested.emit(self)
```

**res://aoi/ui/ui_mgr.gd**
```gdscript
class_name AOIUI
extends AOIService
## Layered UI stack manager with modal priority, toast banner, and safe confirmation dialogs.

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
	return true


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


func toast(msg: String, accent: Color = Color(0.95, 0.85, 0.48, 1.0), hold_sec: float = 2.2) -> void:
	if not is_instance_valid(_toast_box):
		return
	while _toast_box.get_child_count() >= 3:
		var oldest: Node = _toast_box.get_child(0)
		_toast_box.remove_child(oldest)
		oldest.queue_free()

	var panel: PanelContainer = PanelContainer.new()
	panel.mouse_filter = Control.MOUSE_FILTER_IGNORE
	var lbl: Label = Label.new()
	lbl.text = msg
	lbl.horizontal_alignment = HORIZONTAL_ALIGNMENT_CENTER
	lbl.add_theme_color_override("font_color", accent)
	panel.add_child(lbl)
	panel.modulate.a = 0.0
	_toast_box.add_child(panel)

	var tw: Tween = panel.create_tween()
	var _p1: PropertyTweener = tw.tween_property(panel, "modulate:a", 1.0, 0.14)
	var _p2: IntervalTweener = tw.tween_interval(hold_sec)
	var _p3: PropertyTweener = tw.tween_property(panel, "modulate:a", 0.0, 0.24)
	var _cb: CallbackTweener = tw.tween_callback(panel.queue_free)


func confirm(title_txt: String, body_txt: String, on_ok: Callable, confirm_label: String = "") -> void:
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
		&"ok_label": confirm_label,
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
	margin.add_theme_constant_override("margin_top", 72)
	ov.add_child(margin)

	var center: CenterContainer = CenterContainer.new()
	center.mouse_filter = Control.MOUSE_FILTER_IGNORE
	margin.add_child(center)

	_toast_box = VBoxContainer.new()
	_toast_box.mouse_filter = Control.MOUSE_FILTER_IGNORE
	_toast_box.add_theme_constant_override("separation", 6)
	center.add_child(_toast_box)
```

**res://aoi/ui/safe_area.gd**
```gdscript
class_name SafeArea
extends MarginContainer
## Dynamic Android/iOS display cutout and 180-degree sensor-landscape safe-area adapter.

var _base_left: int = 0
var _base_top: int = 0
var _base_right: int = 0
var _base_bottom: int = 0
var _last_safe: Rect2i = Rect2i()
var _last_win: Vector2i = Vector2i.ZERO
var _watch_mobile: bool = false


func _ready() -> void:
	_base_left = get_theme_constant("margin_left")
	_base_top = get_theme_constant("margin_top")
	_base_right = get_theme_constant("margin_right")
	_base_bottom = get_theme_constant("margin_bottom")
	_watch_mobile = OS.has_feature("mobile") or DisplayServer.is_touchscreen_available()
	call_deferred("_apply")
	var err: Error = get_viewport().size_changed.connect(_on_size_changed) as Error
	if err != OK:
		push_warning("[SafeArea] Connect failed (%d)" % err)


func _process(_delta: float) -> void:
	if not _watch_mobile:
		return
	var safe: Rect2i = DisplayServer.get_display_safe_area()
	var win: Vector2i = DisplayServer.window_get_size()
	if safe != _last_safe or win != _last_win:
		_apply()


func _on_size_changed() -> void:
	call_deferred("_apply")


func _apply() -> void:
	if not is_inside_tree():
		return
	var safe: Rect2i = DisplayServer.get_display_safe_area()
	var win: Vector2i = DisplayServer.window_get_size()
	_last_safe = safe
	_last_win = win
	if win.x <= 0 or win.y <= 0 or safe.size == Vector2i.ZERO:
		return

	var vp: Vector2 = get_viewport_rect().size
	var sx: float = vp.x / float(win.x)
	var sy: float = vp.y / float(win.y)

	add_theme_constant_override("margin_left", maxi(_base_left, int(float(safe.position.x) * sx)))
	add_theme_constant_override("margin_top", maxi(_base_top, int(float(safe.position.y) * sy)))
	add_theme_constant_override("margin_right", maxi(_base_right, int(float(win.x - safe.end.x) * sx)))
	add_theme_constant_override("margin_bottom", maxi(_base_bottom, int(float(win.y - safe.end.y) * sy)))
```

**res://aoi/ui/joypad.gd**
```gdscript
class_name Joypad
extends Control
## Floating-origin virtual thumbstick with touch-index lock and auto-sprint ring.

signal moved(dir: Vector2)
signal sprint_state_changed(active: bool)

@export var max_radius: float = 84.0
@export var deadzone: float = 0.14
@export var sprint_threshold: float = 0.90
@export var ring_color: Color = Color(1.0, 1.0, 1.0, 0.24)
@export var knob_color: Color = Color(0.95, 0.85, 0.56, 0.78)
@export var sprint_color: Color = Color(0.40, 0.92, 1.0, 0.88)

var dir: Vector2 = Vector2.ZERO
var _touch_idx: int = -1
var _rest_center: Vector2 = Vector2.ZERO
var _active_origin: Vector2 = Vector2.ZERO
var _knob: Vector2 = Vector2.ZERO
var _sprinting: bool = false


func _ready() -> void:
	_rest_center = size * 0.5
	_active_origin = _rest_center
	var err: Error = resized.connect(_on_resized) as Error
	if err != OK:
		push_warning("[Joypad] Connect resized failed (%d)" % err)


func _notification(what: int) -> void:
	if what == NOTIFICATION_VISIBILITY_CHANGED and not is_visible_in_tree():
		_reset()


func _on_resized() -> void:
	_rest_center = size * 0.5
	if _touch_idx == -1:
		_active_origin = _rest_center
	queue_redraw()


func _input(event: InputEvent) -> void:
	if not is_visible_in_tree():
		return
	if AOIApp.ui != null and AOIApp.ui.has_modal():
		if _touch_idx != -1:
			_reset()
		return

	if event is InputEventScreenTouch:
		var touch: InputEventScreenTouch = event as InputEventScreenTouch
		if touch.pressed and _touch_idx == -1:
			if get_global_rect().has_point(touch.position):
				_touch_idx = touch.index
				var local_pt: Vector2 = get_global_transform_with_canvas().affine_inverse() * touch.position
				_active_origin = Vector2(
					clampf(local_pt.x, max_radius * 0.5, size.x - max_radius * 0.5),
					clampf(local_pt.y, max_radius * 0.5, size.y - max_radius * 0.5)
				)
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
	var active_ring: Color = sprint_color if _sprinting else ring_color
	draw_arc(_active_origin, max_radius, 0.0, TAU, 40, active_ring, 3.0, true)
	draw_circle(_active_origin + _knob, max_radius * 0.38, sprint_color if _sprinting else knob_color)


func _update_from_global(global_pos: Vector2) -> void:
	var local_pos: Vector2 = get_global_transform_with_canvas().affine_inverse() * global_pos
	var delta_v: Vector2 = (local_pos - _active_origin).limit_length(max_radius)
	_knob = delta_v

	var ratio: float = delta_v.length() / maxf(1.0, max_radius)
	if ratio <= deadzone:
		dir = Vector2.ZERO
	else:
		var strength: float = (ratio - deadzone) / maxf(0.001, 1.0 - deadzone)
		dir = delta_v.normalized() * strength

	var next_sprint: bool = ratio >= sprint_threshold and dir.y < -0.35
	if next_sprint != _sprinting:
		_sprinting = next_sprint
		sprint_state_changed.emit(_sprinting)

	moved.emit(dir)
	queue_redraw()


func _reset() -> void:
	_touch_idx = -1
	_active_origin = _rest_center
	_knob = Vector2.ZERO
	dir = Vector2.ZERO
	if _sprinting:
		_sprinting = false
		sprint_state_changed.emit(false)
	moved.emit(Vector2.ZERO)
	queue_redraw()
```

**res://aoi/ui/combat_touch_btn.gd**
```gdscript
class_name CombatTouchBtn
extends Control
## Multi-touch tactical button with touch-index lock, cooldown sweep, disabled feedback, and drag-to-aim passthrough.

signal pressed
signal button_down
signal button_up
signal dragged(relative: Vector2)

@export var label_text: String = "":
	set(val):
		label_text = val
		queue_redraw()
@export var accent_color: Color = Color(0.92, 0.78, 0.44, 0.92)
@export var circular: bool = true
@export var forward_look_drag: bool = false

var is_disabled: bool = false:
	set(val):
		is_disabled = val
		queue_redraw()

var cooldown_ratio: float = 0.0:
	set(val):
		cooldown_ratio = clampf(val, 0.0, 1.0)
		queue_redraw()

var _touch_idx: int = -1
var _held: bool = false
var _highlighted: bool = false


func _ready() -> void:
	mouse_filter = Control.MOUSE_FILTER_IGNORE


func _notification(what: int) -> void:
	if what == NOTIFICATION_VISIBILITY_CHANGED and not is_visible_in_tree():
		_release_touch()


func set_active_highlight(active: bool) -> void:
	_highlighted = active
	queue_redraw()


func _input(event: InputEvent) -> void:
	if not is_visible_in_tree():
		return
	if AOIApp.ui != null and AOIApp.ui.has_modal():
		_release_touch()
		return

	if event is InputEventScreenTouch:
		var touch: InputEventScreenTouch = event as InputEventScreenTouch
		if touch.pressed and _touch_idx == -1:
			if get_global_rect().has_point(touch.position):
				if is_disabled:
					if AOIApp.audio != null:
						AOIApp.audio.play_ui(&"ui_disabled")
					get_viewport().set_input_as_handled()
					return
				_touch_idx = touch.index
				_held = true
				button_down.emit()
				pressed.emit()
				queue_redraw()
				get_viewport().set_input_as_handled()
		elif not touch.pressed and touch.index == _touch_idx:
			_release_touch()
			get_viewport().set_input_as_handled()
	elif event is InputEventScreenDrag:
		var drag: InputEventScreenDrag = event as InputEventScreenDrag
		if drag.index == _touch_idx:
			if forward_look_drag:
				dragged.emit(drag.relative)
			get_viewport().set_input_as_handled()


func _draw() -> void:
	var c: Vector2 = size * 0.5
	var rad: float = minf(size.x, size.y) * 0.46

	var fill_col: Color = Color(0.08, 0.11, 0.17, 0.72)
	if is_disabled:
		fill_col = Color(0.06, 0.07, 0.10, 0.52)
	elif _held:
		fill_col = Color(accent_color.r * 0.45, accent_color.g * 0.45, accent_color.b * 0.45, 0.88)
	elif _highlighted:
		fill_col = Color(0.14, 0.34, 0.46, 0.84)

	var rim_col: Color = accent_color if (_held or _highlighted) else Color(accent_color.r, accent_color.g, accent_color.b, 0.68)
	if is_disabled:
		rim_col = Color(0.42, 0.45, 0.52, 0.42)

	if circular:
		draw_circle(c, rad, fill_col)
		draw_arc(c, rad, 0.0, TAU, 36, rim_col, 2.6 if (_held or _highlighted) else 1.8, true)
		if cooldown_ratio > 0.01:
			draw_arc(c, rad - 3.0, -PI * 0.5, -PI * 0.5 + TAU * cooldown_ratio, 32, Color(0.38, 0.88, 1.0, 0.9), 4.0, true)
	else:
		var box: Rect2 = Rect2(Vector2(2.0, 2.0), size - Vector2(4.0, 4.0))
		draw_rect(box, fill_col, true)
		draw_rect(box, rim_col, false, 2.0)

	var font: Font = get_theme_default_font()
	if font != null and not label_text.is_empty():
		var fsize: int = maxi(13, int(rad * 0.32))
		var t_sz: Vector2 = font.get_string_size(label_text, HORIZONTAL_ALIGNMENT_CENTER, -1, fsize)
		var t_pos: Vector2 = Vector2(c.x - t_sz.x * 0.5, c.y + float(fsize) * 0.35)
		var t_col: Color = Color(0.62, 0.65, 0.72, 0.75) if is_disabled else Color(0.96, 0.95, 0.90, 1.0)
		draw_string(font, t_pos, label_text, HORIZONTAL_ALIGNMENT_LEFT, -1, fsize, t_col)


func _release_touch() -> void:
	if _touch_idx != -1 or _held:
		_touch_idx = -1
		_held = false
		button_up.emit()
		queue_redraw()
```

**res://aoi/ui/tactical_radar.gd**
```gdscript
class_name TacticalRadar
extends Control
## Real-time Sanctum radar tracking player orientation, Constructs, Bosses, and Shrines.

@export var radar_range_m: float = 36.0

var _player: Pawn = null
var _world: WorldCtx = null
var _tick_t: float = 0.0


func bind(player_pawn: Pawn, ctx: WorldCtx) -> void:
	_player = player_pawn
	_world = ctx
	queue_redraw()


func _process(delta: float) -> void:
	_tick_t += delta
	if _tick_t >= 0.05:
		_tick_t = 0.0
		queue_redraw()


func _draw() -> void:
	var c: Vector2 = size * 0.5
	var rad: float = minf(size.x, size.y) * 0.47
	if rad <= 4.0:
		return

	draw_circle(c, rad, Color(0.04, 0.08, 0.12, 0.78))
	draw_arc(c, rad * 0.52, 0.0, TAU, 32, Color(0.32, 0.58, 0.68, 0.28), 1.0, true)
	draw_arc(c, rad, 0.0, TAU, 40, Color(0.84, 0.72, 0.42, 0.75), 2.0, true)

	var cone: PackedVector2Array = PackedVector2Array([
		c,
		c + Vector2(-rad * 0.36, -rad * 0.72),
		c + Vector2(rad * 0.36, -rad * 0.72),
	])
	draw_colored_polygon(cone, Color(0.35, 0.88, 1.0, 0.14))
	draw_circle(c, 4.2, Color(0.38, 0.94, 1.0, 1.0))

	if not is_instance_valid(_player) or not is_instance_valid(_world):
		return

	var yaw: float = _player.cam_rig.rotation.y if _player.cam_rig != null else _player.rotation.y
	var cam_fwd: Vector2 = Vector2(-sin(yaw), -cos(yaw))
	var cam_right: Vector2 = Vector2(cos(yaw), -sin(yaw))
	var p_pos: Vector3 = _player.global_position
	var sc: float = rad / maxf(1.0, radar_range_m)

	for sh: Node3D in _world.interactables():
		if not is_instance_valid(sh):
			continue
		var d3_s: Vector3 = sh.global_position - p_pos
		var loc_s: Vector2 = Vector2(Vector2(d3_s.x, d3_s.z).dot(cam_right), -Vector2(d3_s.x, d3_s.z).dot(cam_fwd))
		var pt_s: Vector2 = c + loc_s.limit_length(radar_range_m - 1.5) * sc
		draw_circle(pt_s, 3.6, Color(0.42, 0.96, 0.76, 0.92))

	for actor_node: Node in _world.actors():
		if not is_instance_valid(actor_node) or actor_node == _player or not (actor_node is Pawn):
			continue
		var other: Pawn = actor_node as Pawn
		if other.team == _player.team or other.is_dead():
			continue

		var d3: Vector3 = other.global_position - p_pos
		var w_off: Vector2 = Vector2(d3.x, d3.z)
		var local_pt: Vector2 = Vector2(w_off.dot(cam_right), -w_off.dot(cam_fwd))
		var blip_pos: Vector2 = c + local_pt.limit_length(radar_range_m - 1.2) * sc

		var is_boss_unit: bool = (other is EnemySentinel) and (other as EnemySentinel).is_boss()
		if is_boss_unit:
			draw_circle(blip_pos, 6.2, Color(1.0, 0.78, 0.24, 1.0))
			draw_circle(blip_pos, 3.2, Color(0.95, 0.18, 0.22, 1.0))
		else:
			draw_circle(blip_pos, 3.8, Color(1.0, 0.32, 0.30, 0.95))
```

**res://aoi/gameplay/attrs.gd**
```gdscript
class_name AttrSet
extends Node
## Attribute & GameplayTag container including HP, Stamina, Spirit Qi (0..100), and Enemy Poise Shield.

signal hp_changed(cur: float, max_val: float)
signal stam_changed(cur: float, max_val: float)
signal qi_changed(cur: float, max_val: float)
signal poise_changed(cur: float, max_val: float)
signal poise_broken
signal tag_changed(tag: StringName, active: bool)
signal died(killer: Node)

class ModMap extends RefCounted:
	var entries: Dictionary[StringName, float] = {}

@export var base_hp: float = 100.0
@export var base_stam: float = 100.0
@export var base_atk: float = 20.0
@export var base_def: float = 10.0
@export var base_poise: float = 0.0

var hp: float = 100.0
var stam: float = 100.0
var qi: float = 0.0
var poise: float = 0.0
var max_qi: float = 100.0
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
	qi = 25.0
	poise = base_poise
	hp_changed.emit(hp, max_hp)
	stam_changed.emit(stam, max_st)
	qi_changed.emit(qi, max_qi)
	poise_changed.emit(poise, maxf(1.0, base_poise))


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
	hp = minf(hp, stat(&"hp"))
	hp_changed.emit(hp, stat(&"hp"))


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


func take_damage(raw_dmg: float, killer: Node = null, poise_dmg: float = 0.0) -> float:
	if _dead or has_tag(&"State.Invuln"):
		return 0.0
	var def_val: float = stat(&"def")
	var dmg: float = maxf(1.0, raw_dmg * (100.0 / (100.0 + def_val)))
	if poise <= 0.0 and base_poise > 0.0:
		dmg *= 1.35

	hp = maxf(0.0, hp - dmg)
	hp_changed.emit(hp, stat(&"hp"))

	if base_poise > 0.0 and poise > 0.0 and poise_dmg > 0.0:
		poise = maxf(0.0, poise - poise_dmg)
		poise_changed.emit(poise, base_poise)
		if poise <= 0.0:
			poise_broken.emit()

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


func add_qi(amount: float) -> void:
	if _dead or amount <= 0.0:
		return
	qi = minf(max_qi, qi + amount)
	qi_changed.emit(qi, max_qi)


func consume_qi(amount: float) -> bool:
	if qi < amount:
		return false
	qi -= amount
	qi_changed.emit(qi, max_qi)
	return true


func is_dead() -> bool:
	return _dead
```

**res://aoi/gameplay/hitbox.gd**
```gdscript
class_name Hitbox3D
extends Area3D
## Offensive Area3D hitbox producing DmgSpec with poise damage and team filtering.

@export var base_dmg: float = 25.0
@export var poise_dmg: float = 18.0
@export var crit_rate: float = 0.15
@export var crit_mult: float = 1.6
@export var knockback_force: float = 6.5
@export var team: int = 0
@export var owner_node: Node = null


func make_spec(weakspot: float = 1.0, target_pos: Vector3 = Vector3.ZERO) -> DmgSpec:
	var is_crit: bool = randf() <= crit_rate
	var amount: float = base_dmg * weakspot * (crit_mult if is_crit else 1.0)
	var src: Node = owner_node if owner_node != null else get_parent()
	var dir: Vector3 = target_pos - global_position
	dir.y = 0.0
	var kb: Vector3 = dir.normalized() * knockback_force if not dir.is_zero_approx() else Vector3.ZERO
	var spec: DmgSpec = DmgSpec.make(amount, is_crit, src, global_position, Vector3.UP, kb, weakspot > 1.0)
	return spec
```

**res://aoi/gameplay/hurtbox.gd**
```gdscript
class_name Hurtbox3D
extends Area3D
## Defensive Area3D hurtbox handling weakspots, poise damage, I-frames, and damage reporting.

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


func apply_hit(spec: DmgSpec, poise_dmg: float = 15.0) -> void:
	if _invuln_t > 0.0 or attrs == null or spec == null or attrs.is_dead():
		return
	var is_weak: bool = weakspot_mult > 1.05 or spec.is_weakspot
	var raw: float = spec.dmg * weakspot_mult
	var applied: float = attrs.take_damage(raw, spec.src, poise_dmg)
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
		apply_hit(hb.make_spec(1.0, global_position), hb.poise_dmg)
```

**res://aoi/gameplay/pool.gd**
```gdscript
class_name ObjectPool
extends Node
## Zero-tree-churn ObjectPool owned by WorldCtx.

class Bucket extends RefCounted:
	var box: Node = null
	var items: Array[Node] = []

var _map: Dictionary[StringName, Bucket] = {}


func prewarm(key: StringName, scene: PackedScene, count: int) -> void:
	if scene == null or count <= 0:
		return
	var b: Bucket = _ensure(key)
	for i: int in count:
		var inst: Node = scene.instantiate()
		_off(inst)
		b.box.add_child(inst)
		b.items.append(inst)


func acquire(key: StringName, scene: PackedScene, xform: Transform3D) -> Node3D:
	if scene == null:
		return null
	var b: Bucket = _ensure(key)
	var inst: Node = null
	if b.items.is_empty():
		inst = scene.instantiate()
		b.box.add_child(inst)
	else:
		var last: int = b.items.size() - 1
		inst = b.items[last]
		b.items.remove_at(last)

	if inst is Node3D:
		var n3d: Node3D = inst as Node3D
		n3d.global_transform = xform
		_on(n3d)
		return n3d
	inst.queue_free()
	return null


func release(key: StringName, inst: Node) -> void:
	if not is_instance_valid(inst):
		return
	_off(inst)
	if _map.has(key):
		var b: Bucket = _map[key]
		if inst.get_parent() != b.box:
			if inst.get_parent() != null:
				inst.get_parent().remove_child(inst)
			b.box.add_child(inst)
		if not b.items.has(inst):
			b.items.append(inst)
	else:
		inst.queue_free()


func _ensure(key: StringName) -> Bucket:
	if _map.has(key):
		return _map[key]
	var box: Node = Node.new()
	box.name = "Pool_" + String(key)
	add_child(box)
	var b: Bucket = Bucket.new()
	b.box = box
	_map[key] = b
	return b


func _on(node: Node) -> void:
	if node is Node3D:
		(node as Node3D).visible = true
	node.process_mode = Node.PROCESS_MODE_INHERIT
	if node is Pawn:
		(node as Pawn).on_pool_spawn()


func _off(node: Node) -> void:
	if node is Pawn:
		(node as Pawn).on_pool_despawn()
	if node is Node3D:
		(node as Node3D).visible = false
	node.process_mode = Node.PROCESS_MODE_DISABLED
```

**res://aoi/gameplay/ballistics.gd**
```gdscript
class_name Ballistics
extends Node3D
## Zero-allocation Sword Qi wave & Flying Blade projectile renderer via MultiMesh RID + intersect_ray_into().

signal impact_occurred(pos: Vector3, normal: Vector3, hit_actor: Node, is_crit: bool)

const MAX_SLOTS: int = 384

class Slot extends RefCounted:
	var pos: Vector3 = Vector3.ZERO
	var vel: Vector3 = Vector3.ZERO
	var life: float = 0.0
	var dmg: float = 28.0
	var poise_dmg: float = 16.0
	var crit_rate: float = 0.2
	var crit_mult: float = 1.65
	var knockback: float = 5.0
	var scale_v: Vector3 = Vector3.ONE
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
	_mat.vertex_color_use_as_albedo = true
	_mat.albedo_color = Color.WHITE

	_mesh = BoxMesh.new()
	_mesh.size = Vector3(0.75, 0.10, 1.35)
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
	crit_rate: float = 0.2,
	crit_mult: float = 1.65,
	color: Color = Color(0.55, 0.96, 1.0, 1.0),
	knockback: float = 5.0,
	poise_dmg: float = 16.0,
	wave_scale: Vector3 = Vector3.ONE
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
	s.poise_dmg = poise_dmg
	s.crit_rate = crit_rate
	s.crit_mult = crit_mult
	s.knockback = knockback
	s.scale_v = wave_scale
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
				hb.apply_hit(DmgSpec.make(final_dmg, is_crit, s.src, hit_pos, hit_nrm, kb_vec), s.poise_dmg)
				hit_node = hb.get_parent()
				is_crit = is_crit or hb.weakspot_mult > 1.05

			impact_occurred.emit(hit_pos, hit_nrm, hit_node, is_crit)
			_remove_slot(i)
			continue

		s.pos = next_pos
		var d: Vector3 = s.vel.normalized()
		var up_v: Vector3 = Vector3.FORWARD if absf(d.y) > 0.98 else Vector3.UP
		var basis: Basis = Basis.looking_at(d, up_v).scaled(s.scale_v)
		RenderingServer.multimesh_instance_set_transform(_mm_rid, i, Transform3D(basis, s.pos))
		i += 1

	RenderingServer.multimesh_set_visible_instances(_mm_rid, _active)


func _remove_slot(idx: int) -> void:
	_active -= 1
	if idx < _active:
		var tmp: Slot = _slots[idx]
		_slots[idx] = _slots[_active]
		_slots[_active] = tmp
```

**res://aoi/gameplay/cam_rig.gd**
```gdscript
class_name CamRig
extends Node3D
## Anime Action RPG third-person SpringArm CamRig with target lock-on tracking, FOV kick, and accessibility shake scale.

@export var sensitivity: float = 0.0036
@export var min_pitch: float = -55.0
@export var max_pitch: float = 65.0
@export var base_fov: float = 72.0
@export var sprint_fov: float = 80.0
@export var flight_fov: float = 88.0
@export var shoulder_offset: Vector3 = Vector3(0.45, 0.22, 0.0)
@export var fov_speed: float = 10.0

@onready var _arm: SpringArm3D = $SpringArm3D
@onready var _cam: Camera3D = $SpringArm3D/Camera3D

var _yaw: float = 0.0
var _pitch: float = -12.0
var _target_fov: float = 72.0
var _trauma: float = 0.0
var _shake_t: float = 0.0
var _lock_target: Node3D = null


func _ready() -> void:
	_target_fov = base_fov
	if _cam != null:
		_cam.fov = base_fov
	if _arm != null:
		_arm.position = shoulder_offset
		var p: Node = get_parent()
		if p is CollisionObject3D:
			_arm.add_excluded_object((p as CollisionObject3D).get_rid())
	_apply_angles()


func _process(delta: float) -> void:
	if _cam != null and not is_equal_approx(_cam.fov, _target_fov):
		_cam.fov = lerpf(_cam.fov, _target_fov, clampf(delta * fov_speed, 0.0, 1.0))

	if is_instance_valid(_lock_target):
		var delta_v: Vector3 = _lock_target.global_position + Vector3(0.0, 1.1, 0.0) - global_position
		var flat: Vector2 = Vector2(delta_v.x, delta_v.z)
		if flat.length() > 0.4:
			var want_yaw: float = atan2(-delta_v.x, -delta_v.z)
			_yaw = lerp_angle(_yaw, want_yaw, clampf(delta * 8.0, 0.0, 1.0))
			var want_pitch: float = clampf(rad_to_deg(atan2(delta_v.y, flat.length())) - 8.0, min_pitch, max_pitch)
			_pitch = lerpf(_pitch, want_pitch, clampf(delta * 6.5, 0.0, 1.0))
			_apply_angles()

	if _trauma > 0.0 and _cam != null:
		var shake_scale: float = 1.0
		if AOIApp.config != null:
			shake_scale = AOIApp.config.get_float("accessibility", "cam_shake", 1.0)
		_trauma = maxf(0.0, _trauma - delta * 2.8)
		_shake_t += delta * 44.0
		var mag: float = _trauma * _trauma * 0.22 * shake_scale
		_cam.h_offset = sin(_shake_t) * mag
		_cam.v_offset = cos(_shake_t * 1.37) * mag
	elif _cam != null:
		_cam.h_offset = 0.0
		_cam.v_offset = 0.0


func set_lock_target(tgt: Node3D) -> void:
	_lock_target = tgt


func rotate_look(delta_px: Vector2) -> void:
	if is_instance_valid(_lock_target):
		return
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


func set_fov(fov_deg: float) -> void:
	_target_fov = clampf(fov_deg, 45.0, 108.0)


func reset_fov() -> void:
	_target_fov = base_fov


func add_shake(amount: float) -> void:
	_trauma = clampf(_trauma + amount, 0.0, 1.0)


func get_forward_flat() -> Vector3:
	var f: Vector3 = -global_transform.basis.z
	f.y = 0.0
	return f.normalized()


func _apply_angles() -> void:
	rotation.y = _yaw
	if _arm != null:
		_arm.rotation_degrees.x = clampf(_pitch, min_pitch, max_pitch)
```

**res://aoi/gameplay/pawn.gd**
```gdscript
class_name Pawn
extends CharacterBody3D
## Xianxia Cultivator & Construct Pawn supporting 4-hit combos, Heavy/Plunge slashes, Vạn Kiếm skill, Thiên Kiếm Ultimate, Perfect Dodge, and SwordFlight.

signal weapon_changed(wpn: Weapon)
signal skill_cooldown_changed(rem: float, total: float)
signal flight_toggled(active: bool)
signal lock_target_changed(tgt: Pawn)
signal perfect_dodge_triggered

@export var char_data: CharData = null
@export var weapon_data: WeaponData = null
@export var team: int = 0
@export var move_speed: float = 7.2
@export var sprint_speed: float = 10.6
@export var flight_speed: float = 18.0
@export var jump_vel: float = 9.2
@export var turn_speed: float = 16.0

@onready var attrs: AttrSet = get_node_or_null("AttrSet") as AttrSet
@onready var fsm: StateMachine = get_node_or_null("StateMachine") as StateMachine
@onready var cam_rig: CamRig = get_node_or_null("CamRig") as CamRig
@onready var visual: Node3D = get_node_or_null("Visual") as Node3D
@onready var weapon: Weapon = get_node_or_null("Weapon") as Weapon
@onready var body_col: CollisionShape3D = get_node_or_null("CollisionShape3D") as CollisionShape3D

var _world: WorldCtx = null
var _gravity: float = 24.0
var _intent: Vector2 = Vector2.ZERO
var _world_intent: Vector2 = Vector2.ZERO
var _use_world_intent: bool = false
var _sprinting: bool = false
var _flying: bool = false
var _jump_buf_t: float = 0.0
var _coyote_t: float = 0.0
var _dash_cd_t: float = 0.0
var _skill_cd_t: float = 0.0
var _hit_flash_t: float = 0.0
var _telegraph_glow: float = 0.0
var _exclude_rids: Array[RID] = []
var _meshes: Array[MeshInstance3D] = []
var _hurtboxes: Array[Hurtbox3D] = []
var _blob_shadow: MeshInstance3D = null
var _flying_sword: Node3D = null
var _flight_trail: Trail3D = null
var _locked_enemy: Pawn = null
var _realm_lv: int = 1


func _ready() -> void:
	if AOIApp.config != null and AOIApp.config.game_cfg != null:
		_gravity = AOIApp.config.game_cfg.gravity

	_hurtboxes = _find_hurtboxes(self)
	_collect_rids_and_meshes(self)
	_apply_char_and_weapon_data()
	_setup_blob_shadow()
	if team == 0:
		_setup_flying_sword()

	if attrs != null:
		var _ed: int = attrs.died.connect(_on_died)
	for hb: Hurtbox3D in _hurtboxes:
		hb.attrs = attrs
		hb.team = team
		hb.world_ctx = _world
		var _eh: int = hb.hit_taken.connect(_on_hit_taken)


func _process(delta: float) -> void:
	if _jump_buf_t > 0.0:
		_jump_buf_t = maxf(0.0, _jump_buf_t - delta)
	if _dash_cd_t > 0.0:
		_dash_cd_t = maxf(0.0, _dash_cd_t - delta)
	if _skill_cd_t > 0.0:
		_skill_cd_t = maxf(0.0, _skill_cd_t - delta)
		var total_cd: float = AOIApp.config.game_cfg.skill_cooldown_sec if (AOIApp.config != null and AOIApp.config.game_cfg != null) else 4.5
		skill_cooldown_changed.emit(_skill_cd_t, total_cd)

	if _hit_flash_t > 0.0:
		_hit_flash_t = maxf(0.0, _hit_flash_t - delta * 6.5)
		_set_shader_float(&"hit_flash", _hit_flash_t)

	if is_instance_valid(_locked_enemy) and _locked_enemy.is_dead():
		clear_lock_target()

	if not _sprinting and not _flying and attrs != null and not is_dead():
		attrs.add_stam(18.0 * delta)

	_update_blob_shadow()


func bind_world(ctx: WorldCtx) -> void:
	_world = ctx
	for hb: Hurtbox3D in _hurtboxes:
		hb.world_ctx = ctx
	if weapon != null:
		weapon.bind_owner(self, ctx, _exclude_rids)


func configure_loadout(c_data: CharData, w_data: WeaponData, realm_lv: int = 1) -> void:
	_realm_lv = maxi(1, realm_lv)
	if c_data != null:
		char_data = c_data
	if w_data != null:
		weapon_data = w_data
	_apply_char_and_weapon_data()


func switch_weapon_slot(slot_idx: int) -> void:
	if is_dead() or AOIApp.data.weapon_order.is_empty():
		return
	var clamped: int = clampi(slot_idx, 0, AOIApp.data.weapon_order.size() - 1)
	var next_w: WeaponData = AOIApp.data.weapon_order[clamped]
	if next_w == null or next_w == weapon_data:
		return
	weapon_data = next_w
	if weapon != null:
		weapon.set_weapon_data(next_w)
		weapon_changed.emit(weapon)
	if AOIApp.save != null and team == 0:
		AOIApp.save.set_weapon_id(next_w.id)
	if AOIApp.audio != null:
		AOIApp.audio.play_ui(&"ui_click")


func set_intent(dir: Vector2) -> void:
	_use_world_intent = false
	_intent = dir.limit_length(1.0)


func set_world_intent(dir: Vector2) -> void:
	_use_world_intent = true
	_world_intent = dir.limit_length(1.0)


func set_sprinting(active: bool) -> void:
	_sprinting = active
	if cam_rig != null and not _flying:
		cam_rig.set_fov(cam_rig.sprint_fov if active else cam_rig.base_fov)


func jump() -> void:
	if is_dead():
		return
	var buf_sec: float = AOIApp.config.game_cfg.jump_buffer_sec if (AOIApp.config != null and AOIApp.config.game_cfg != null) else 0.14
	_jump_buf_t = buf_sec


func trigger_attack(heavy: bool = false) -> void:
	if is_dead() or fsm == null:
		return
	if fsm.current != null and fsm.current.name == "Attack":
		var st_atk: StateAttack = fsm.current as StateAttack
		if st_atk != null:
			st_atk.queue_next_hit(heavy)
		return
	var msg: Dictionary[StringName, Variant] = {&"heavy": heavy}
	fsm.go_to(&"Attack", msg)


func trigger_dash() -> void:
	if is_dead() or _dash_cd_t > 0.0 or fsm == null:
		return
	var cost: float = char_data.dash_cost if char_data != null else 18.0
	if attrs != null and not attrs.use_stam(cost):
		return
	_dash_cd_t = AOIApp.config.game_cfg.dash_cooldown_sec if (AOIApp.config != null and AOIApp.config.game_cfg != null) else 0.65
	_check_perfect_dodge()
	var dash_msg: Dictionary[StringName, Variant] = {&"dir": compute_desired_move_dir()}
	fsm.go_to(&"Dash", dash_msg)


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
		_flight_trail.emitting = active
		if not active:
			_flight_trail.clear()
	if cam_rig != null:
		cam_rig.set_fov(cam_rig.flight_fov if active else cam_rig.base_fov)
	flight_toggled.emit(active)


func is_flying() -> bool:
	return _flying


func trigger_skill_volley() -> void:
	if is_dead() or _skill_cd_t > 0.0 or _world == null or _world.ballistics == null:
		return
	if attrs != null and not attrs.use_stam(20.0):
		return
	var total_cd: float = AOIApp.config.game_cfg.skill_cooldown_sec if (AOIApp.config != null and AOIApp.config.game_cfg != null) else 4.5
	_skill_cd_t = total_cd
	skill_cooldown_changed.emit(_skill_cd_t, total_cd)

	var atk_val: float = attrs.stat(&"atk") if attrs != null else 120.0
	var dmg: float = atk_val * 0.85
	var base_dir: Vector3 = get_combat_forward()
	var origin: Vector3 = global_position + Vector3(0.0, 1.35, 0.0) + base_dir * 0.7
	var wave_col: Color = weapon_data.qi_color if weapon_data != null else Color(0.42, 0.94, 1.0, 1.0)

	for idx: int in 7:
		var ang: float = (float(idx) - 3.0) * 0.09
		var d: Vector3 = base_dir.rotated(Vector3.UP, ang).normalized()
		var off: Vector3 = Vector3(float(idx - 3) * 0.35, 0.2 + absf(float(idx - 3)) * 0.12, 0.0)
		_world.ballistics.spawn(
			origin + off, d, 58.0, dmg, 1.4, self, _exclude_rids, team, 0.28, 1.75, wave_col, 8.0, 24.0, Vector3(1.2, 1.0, 1.1)
		)
	if attrs != null:
		attrs.add_qi(18.0)
	if cam_rig != null:
		cam_rig.add_shake(0.28)
	if AOIApp.audio != null:
		AOIApp.audio.play_sfx_3d_id(&"skill", global_position)


func trigger_ultimate() -> void:
	if is_dead() or _world == null or attrs == null or not attrs.consume_qi(100.0):
		return
	var center: Vector3 = global_position + get_combat_forward() * 6.5
	var tgt: Pawn = _find_nearest_enemy(18.0)
	if tgt != null:
		center = tgt.global_position
		rotate_visual_toward(center - global_position, 1.0)

	if _world.vfx_mgr != null:
		_world.vfx_mgr.spawn_heaven_swords(center, weapon_data.qi_color if weapon_data != null else Color(1.0, 0.86, 0.42, 1.0))
	if cam_rig != null:
		cam_rig.add_shake(0.55)
	if AOIApp.audio != null:
		AOIApp.audio.play_sfx_3d_id(&"ultimate", center)

	var atk_val: float = attrs.stat(&"atk")
	var ult_dmg: float = atk_val * 3.8
	var space_state: PhysicsDirectSpaceState3D = PhysicsServer3D.space_get_direct_state(get_world_3d().space)
	if space_state != null:
		var sphere: SphereShape3D = SphereShape3D.new()
		sphere.radius = 9.5
		var params: PhysicsShapeQueryParameters3D = PhysicsShapeQueryParameters3D.new()
		params.shape = sphere
		params.transform = Transform3D(Basis.IDENTITY, center + Vector3(0.0, 1.0, 0.0))
		params.collision_mask = 1 << 4
		params.collide_with_areas = true
		params.collide_with_bodies = false
		params.exclude = _exclude_rids
		var hits: Array[Dictionary] = space_state.intersect_shape(params, 16)
		var hit_actors: Array[Node] = []
		for h: Dictionary in hits:
			var col_v: Variant = h.get("collider", null)
			if col_v is Hurtbox3D:
				var hb: Hurtbox3D = col_v
				var p_node: Node = hb.get_parent()
				if hb.team == team or hit_actors.has(p_node):
					continue
				hit_actors.append(p_node)
				var kb: Vector3 = (hb.global_position - center).normalized() * 14.0
				hb.apply_hit(DmgSpec.make(ult_dmg, true, self, hb.global_position, Vector3.UP, kb), 80.0)
	_world.trigger_hitstop(0.075)


func toggle_lock_target() -> void:
	if is_instance_valid(_locked_enemy):
		clear_lock_target()
		return
	var cand: Pawn = _find_nearest_enemy(26.0)
	if cand != null:
		_locked_enemy = cand
		if cam_rig != null:
			cam_rig.set_lock_target(cand)
		lock_target_changed.emit(cand)


func clear_lock_target() -> void:
	_locked_enemy = null
	if cam_rig != null:
		cam_rig.set_lock_target(null)
	lock_target_changed.emit(null)


func get_locked_enemy() -> Pawn:
	return _locked_enemy


func fire_enemy_bolt(origin: Vector3, dir: Vector3, speed: float, dmg: float, color: Color) -> void:
	if is_dead() or _world == null or _world.ballistics == null:
		return
	_world.ballistics.spawn(origin, dir, speed, dmg, 2.5, self, _exclude_rids, team, 0.05, 1.4, color, 3.0, 10.0, Vector3(0.65, 0.9, 0.65))


func look_delta(delta_px: Vector2) -> void:
	if cam_rig != null:
		cam_rig.rotate_look(delta_px)


func is_dead() -> bool:
	return attrs != null and attrs.is_dead()


func set_telegraph_glow(val: float) -> void:
	_telegraph_glow = val
	_set_shader_float(&"telegraph_glow", val)


func is_telegraphing() -> bool:
	return _telegraph_glow > 0.2


func apply_knockback(impulse: Vector3) -> void:
	velocity += impulse


func get_combat_forward() -> Vector3:
	var best_tgt: Pawn = _locked_enemy if is_instance_valid(_locked_enemy) else _find_nearest_enemy(7.5)
	if best_tgt != null and team == 0:
		var d_tgt: Vector3 = best_tgt.global_position - global_position
		d_tgt.y = 0.0
		if not d_tgt.is_zero_approx():
			return d_tgt.normalized()
	var move_d: Vector3 = compute_desired_move_dir()
	if not move_d.is_zero_approx():
		return move_d
	if visual != null:
		var vf: Vector3 = -visual.global_transform.basis.z
		vf.y = 0.0
		if not vf.is_zero_approx():
			return vf.normalized()
	if cam_rig != null:
		return cam_rig.get_forward_flat()
	return (-global_transform.basis.z).normalized()


func compute_desired_move_dir() -> Vector3:
	if _use_world_intent:
		return Vector3(_world_intent.x, 0.0, _world_intent.y).normalized()
	var cam_basis: Basis = cam_rig.global_transform.basis if cam_rig != null else global_transform.basis
	var d: Vector3 = cam_basis * Vector3(_intent.x, 0.0, _intent.y)
	d.y = 0.0
	return d.normalized()


func get_flight
