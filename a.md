Dưới đây là **Đợt 5/5** hoàn thiện toàn bộ dự án (Custom Mobile Touch Controls, Radar chiến thuật, Pawn & Ballistics nâng cấp tương thích Godot 4.8 + Jolt Physics, AI Enemy đa dạng, Lobby 3D Showcase, đầy đủ Prefabs, Worlds, UI Scenes, Data & Input Config):

**res://aoi/ui/combat_touch_btn.gd**
```gdscript
class_name CombatTouchBtn
extends Control
## Multi-touch thumb-ergonomic tactical button with touch-index locking, radial cooldown sweep, and optional drag-to-aim passthrough.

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

	if event is InputEventScreenTouch:
		var touch: InputEventScreenTouch = event as InputEventScreenTouch
		if touch.pressed and _touch_idx == -1:
			if not is_disabled and get_global_rect().has_point(touch.position):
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
		fill_col = Color(0.06, 0.07, 0.10, 0.54)
	elif _held:
		fill_col = Color(accent_color.r * 0.45, accent_color.g * 0.45, accent_color.b * 0.45, 0.88)
	elif _highlighted:
		fill_col = Color(0.14, 0.34, 0.46, 0.84)

	var rim_col: Color = accent_color if (_held or _highlighted) else Color(accent_color.r, accent_color.g, accent_color.b, 0.65)
	if is_disabled:
		rim_col = Color(0.42, 0.45, 0.52, 0.42)

	if circular:
		draw_circle(c, rad, fill_col)
		draw_arc(c, rad, 0.0, TAU, 40, rim_col, 2.5 if (_held or _highlighted) else 1.8, true)
		if cooldown_ratio > 0.01:
			draw_arc(c, rad - 3.0, -PI * 0.5, -PI * 0.5 + TAU * cooldown_ratio, 36, Color(0.38, 0.88, 1.0, 0.9), 4.0, true)
	else:
		var box: Rect2 = Rect2(Vector2(2.0, 2.0), size - Vector2(4.0, 4.0))
		draw_rect(box, fill_col, true)
		draw_rect(box, rim_col, false, 2.0)

	var font: Font = get_theme_default_font()
	if font != null and not label_text.is_empty():
		var fsize: int = maxi(13, int(rad * 0.34))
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
## Real-time tactical compass minimap tracking player orientation, Constructs, and Bosses.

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
	if _tick_t >= 0.04:
		_tick_t = 0.0
		queue_redraw()


func _draw() -> void:
	var c: Vector2 = size * 0.5
	var rad: float = minf(size.x, size.y) * 0.47
	if rad <= 4.0:
		return

	draw_circle(c, rad, Color(0.04, 0.08, 0.12, 0.76))
	draw_arc(c, rad * 0.52, 0.0, TAU, 32, Color(0.32, 0.58, 0.68, 0.28), 1.0, true)
	draw_arc(c, rad, 0.0, TAU, 44, Color(0.84, 0.72, 0.42, 0.72), 2.0, true)

	draw_line(c - Vector2(rad * 0.9, 0.0), c + Vector2(rad * 0.9, 0.0), Color(0.4, 0.6, 0.7, 0.18), 1.0)
	draw_line(c - Vector2(0.0, rad * 0.9), c + Vector2(0.0, rad * 0.9), Color(0.4, 0.6, 0.7, 0.18), 1.0)

	var cone: PackedVector2Array = PackedVector2Array([
		c,
		c + Vector2(-rad * 0.36, -rad * 0.72),
		c + Vector2(rad * 0.36, -rad * 0.72),
	])
	draw_colored_polygon(cone, Color(0.35, 0.88, 1.0, 0.12))
	draw_circle(c, 4.2, Color(0.38, 0.94, 1.0, 1.0))

	if not is_instance_valid(_player) or not is_instance_valid(_world):
		return

	var yaw: float = _player.cam_rig.rotation.y if _player.cam_rig != null else _player.rotation.y
	var cam_fwd: Vector2 = Vector2(-sin(yaw), -cos(yaw))
	var cam_right: Vector2 = Vector2(cos(yaw), -sin(yaw))
	var p_pos: Vector3 = _player.global_position
	var sc: float = rad / maxf(1.0, radar_range_m)

	for actor_node: Node in _world.actors():
		if not is_instance_valid(actor_node) or actor_node == _player or not (actor_node is Pawn):
			continue
		var other: Pawn = actor_node as Pawn
		if other.team == _player.team or other.is_dead():
			continue

		var d3: Vector3 = other.global_position - p_pos
		var w_off: Vector2 = Vector2(d3.x, d3.z)
		var local_pt: Vector2 = Vector2(w_off.dot(cam_right), -w_off.dot(cam_fwd))
		var clamped_pt: Vector2 = local_pt.limit_length(radar_range_m - 1.2)
		var blip_pos: Vector2 = c + clamped_pt * sc

		var is_boss_unit: bool = false
		if other is EnemySentinel:
			is_boss_unit = (other as EnemySentinel).is_boss()

		if is_boss_unit:
			draw_circle(blip_pos, 6.2, Color(1.0, 0.78, 0.24, 1.0))
			draw_circle(blip_pos, 3.2, Color(0.95, 0.18, 0.22, 1.0))
		else:
			draw_circle(blip_pos, 3.8, Color(1.0, 0.32, 0.30, 0.95))
```

**res://aoi/gameplay/pawn.gd**
```gdscript
class_name Pawn
extends CharacterBody3D
## Controllable CharacterBody3D Pawn supporting StateMachine, Weapon switching, SwordFlight (Trail3D), Melee, Skills, and ObjectPool lifecycle.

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
@onready var body_col: CollisionShape3D = get_node_or_null("CollisionShape3D") as CollisionShape3D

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
var _hurtboxes: Array[Hurtbox3D] = []
var _blob_shadow: MeshInstance3D = null
var _flying_sword: Node3D = null
var _flight_trail: Trail3D = null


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
		var err_d: int = attrs.died.connect(_on_died)
		if err_d != OK:
			push_warning("[Pawn] Connect died failed (%d)" % err_d)

	for hb: Hurtbox3D in _hurtboxes:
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
	for hb: Hurtbox3D in _hurtboxes:
		hb.world_ctx = ctx


func configure_loadout(c_data: CharData, w_data: WeaponData) -> void:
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


func set_aiming(active: bool) -> void:
	_aiming = active
	if cam_rig != null:
		cam_rig.set_aiming(active)


func is_aiming() -> bool:
	return _aiming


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
		_flight_trail.emitting = active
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


func fire_enemy_bolt(origin: Vector3, dir: Vector3, speed: float, dmg: float, color: Color) -> void:
	if is_dead() or _world == null or _world.ballistics == null:
		return
	_world.ballistics.spawn(
		origin,
		dir,
		speed,
		dmg,
		2.6,
		self,
		_exclude_rids,
		team,
		0.06,
		1.4,
		color,
		2.5
	)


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


func set_visual_tint(primary: Color, accent: Color) -> void:
	if visual == null:
		return
	for child: Node in visual.get_children():
		if child is MeshInstance3D:
			var mi: MeshInstance3D = child as MeshInstance3D
			var mat: Material = mi.get_active_material(0)
			if mat is ShaderMaterial:
				var sm: ShaderMaterial = mat as ShaderMaterial
				if mi.name == "RobeBody" or mi.name == "BodyMesh":
					sm.set_shader_parameter(&"tint_color", primary)
				elif mi.name == "Shoulders" or mi.name == "SwordSheath" or mi.name == "HeadCrest":
					sm.set_shader_parameter(&"tint_color", accent)


func on_pool_spawn() -> void:
	_intent = Vector2.ZERO
	_world_intent = Vector2.ZERO
	_firing_held = false
	_flying = false
	_hit_flash_t = 0.0
	_set_hit_flash(0.0)
	velocity = Vector3.ZERO
	if visual != null:
		visual.scale = Vector3.ONE
	if body_col != null:
		body_col.set_deferred("disabled", false)
	for hb: Hurtbox3D in _hurtboxes:
		if is_instance_valid(hb):
			hb.set_deferred("monitorable", true)
			hb.set_deferred("monitoring", true)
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
	if body_col != null:
		body_col.set_deferred("disabled", true)
	for hb: Hurtbox3D in _hurtboxes:
		if is_instance_valid(hb):
			hb.set_deferred("monitorable", false)
			hb.set_deferred("monitoring", false)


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
		set_visual_tint(char_data.primary_color, char_data.accent_color)

	if weapon != null:
		if weapon_data != null:
			weapon.set_weapon_data(weapon_data)
		elif char_data != null and not char_data.default_weapon_id.is_empty():
			var w: WeaponData = AOIApp.data.get_weapon(char_data.default_weapon_id)
			if w != null:
				weapon_data = w
				weapon.set_weapon_data(w)
		weapon_changed.emit(weapon)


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
	if _blob_shadow == null or not is_inside_tree():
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

	var taper: Curve = Curve.new()
	taper.add_point(Vector2(0.0, 1.0))
	taper.add_point(Vector2(1.0, 0.0))

	var glow: Gradient = Gradient.new()
	glow.set_color(0, Color(0.75, 0.96, 1.0, 0.95))
	glow.set_color(1, Color(0.22, 0.72, 1.0, 0.0))

	var trail: Trail3D = Trail3D.new()
	trail.name = "SwordTrail"
	trail.emitting = false
	trail.limit_mode = Trail3D.LIMIT_MODE_LIFETIME
	trail.lifetime = 0.45
	trail.min_section_length = 0.15
	trail.width = 0.55
	trail.width_curve = taper
	trail.color = Color(0.38, 0.88, 1.0, 0.9)
	trail.color_gradient = glow
	trail.mesh_alignment = LineBase3D.MESH_ALIGNMENT_BILLBOARD
	trail.material_mode = LineBase3D.MATERIAL_MODE_ADD
	trail.cast_shadow = GeometryInstance3D.SHADOW_CASTING_SETTING_OFF
	trail.position = Vector3(0.0, 0.0, 1.1)
	sword_root.add_child(trail)
	_flight_trail = trail
```

**res://aoi/gameplay/ballistics.gd**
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
	_mat.vertex_color_use_as_albedo = true
	_mat.albedo_color = Color.WHITE

	_mesh = BoxMesh.new()
	_mesh.size = Vector3(0.09, 0.09, 0.85)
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

**res://game/controller/player_ctrl.gd**
```gdscript
class_name PlayerCtrl
extends BaseCtrl
## Hybrid Mobile + Desktop + Gamepad PlayerCtrl with dedicated look touch-index locking, drag-while-firing, and auto mouse capture.

signal pause_requested

var _stick: Vector2 = Vector2.ZERO
var _look_touch_idx: int = -1
var _touch_fire_held: bool = false
var _touch_sprint: bool = false
var _touch_aim: bool = false


func _ready() -> void:
	if not OS.has_feature("mobile") and not DisplayServer.is_touchscreen_available():
		Input.set_mouse_mode(Input.MOUSE_MODE_CAPTURED)


func _exit_tree() -> void:
	Input.set_mouse_mode(Input.MOUSE_MODE_VISIBLE)


func set_stick(dir: Vector2) -> void:
	_stick = dir.limit_length(1.0)


func set_touch_sprint(active: bool) -> void:
	_touch_sprint = active


func toggle_touch_aim() -> bool:
	_touch_aim = not _touch_aim
	if pawn != null:
		pawn.set_aiming(_touch_aim)
	return _touch_aim


func look_drag(rel: Vector2) -> void:
	if pawn != null:
		pawn.look_delta(rel)


func switch_slot(slot_idx: int) -> void:
	if pawn != null:
		pawn.switch_weapon_slot(slot_idx)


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
		if Input.get_mouse_mode() == Input.MOUSE_MODE_CAPTURED:
			return
		var touch: InputEventScreenTouch = event as InputEventScreenTouch
		if touch.pressed and _look_touch_idx == -1:
			_look_touch_idx = touch.index
		elif not touch.pressed and touch.index == _look_touch_idx:
			_look_touch_idx = -1
	elif event is InputEventScreenDrag:
		if Input.get_mouse_mode() == Input.MOUSE_MODE_CAPTURED:
			return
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
			_touch_aim = mb.pressed
			pawn.set_aiming(mb.pressed)
	elif event is InputEventMouseMotion:
		if Input.get_mouse_mode() == Input.MOUSE_MODE_CAPTURED:
			var motion: InputEventMouseMotion = event as InputEventMouseMotion
			pawn.look_delta(motion.relative)
	elif event.is_action_pressed("jump"):
		pawn.jump()
	elif event.is_action_pressed("dash") or event.is_action_pressed("dodge"):
		pawn.trigger_dash()
	elif event.is_action_pressed("reload"):
		pawn.reload_weapon()
	elif event.is_action_pressed("flight"):
		pawn.toggle_flight()
	elif event.is_action_pressed("skill_1"):
		pawn.trigger_skill_volley()
	elif event.is_action_pressed("melee"):
		pawn.trigger_melee_slash()
	elif event.is_action_pressed("weapon_slot_1"):
		switch_slot(0)
	elif event.is_action_pressed("weapon_slot_2"):
		switch_slot(1)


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
	pawn.set_sprinting(_touch_sprint or Input.is_action_pressed("sprint"))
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

**res://game/controller/ai_ctrl.gd**
```gdscript
class_name AICtrl
extends BaseCtrl
## World-space AI Controller supporting Grunt rush, Ranger kite, and Boss multi-bolt fan volleys.

@export var aggro_range: float = 44.0
@export var preferred_range: float = 13.0
@export var fire_interval: float = 1.65

var target: Pawn = null
var archetype: int = 0
var _fire_t: float = 0.9
var _strafe_sign: float = 1.0
var _strafe_t: float = 2.0


func set_target(t: Pawn) -> void:
	target = t


func configure_archetype(arch_id: int) -> void:
	archetype = arch_id
	match arch_id:
		1:
			preferred_range = 19.0
			fire_interval = 1.25
		2:
			preferred_range = 11.5
			fire_interval = 1.45
		_:
			preferred_range = 10.5
			fire_interval = 1.80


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
		pawn.set_world_intent(Vector2(strafe.x, strafe.z) * 0.78)

	_fire_t -= delta
	if _fire_t <= 0.0 and dist <= aggro_range:
		_fire_t = fire_interval * randf_range(0.85, 1.2)
		if dist <= 2.9:
			pawn.trigger_melee_slash()
		else:
			var muzzle: Vector3 = pawn.global_position + Vector3(0.0, 1.35, 0.0) + dir_to_tgt * 0.75
			var aim_pt: Vector3 = target.global_position + Vector3(0.0, 1.1, 0.0)
			var shot_dir: Vector3 = (aim_pt - muzzle).normalized()
			if archetype == 2:
				for i: int in 3:
					var fan: Vector3 = shot_dir.rotated(Vector3.UP, float(i - 1) * 0.14).normalized()
					pawn.fire_enemy_bolt(muzzle, fan, 46.0, 28.0, Color(1.0, 0.62, 0.18, 1.0))
			else:
				var spd: float = 52.0 if archetype == 1 else 40.0
				var bolt_col: Color = Color(0.88, 0.32, 1.0, 1.0) if archetype == 1 else Color(1.0, 0.34, 0.30, 1.0)
				pawn.fire_enemy_bolt(muzzle, shot_dir, spd, 22.0, bolt_col)
```

**res://game/world/enemy_sentinel.gd**
```gdscript
class_name EnemySentinel
extends Pawn
## Pooled Sanctum Construct enemy supporting Grunt, Ranger, and Boss archetypes.

enum Archetype {
	GRUNT,
	RANGER,
	BOSS,
}

@onready var ai_ctrl: AICtrl = get_node_or_null("AICtrl") as AICtrl

var wave_tier: int = 1
var archetype: Archetype = Archetype.GRUNT


func setup_wave(target_pawn: Pawn, tier: int, ctx: WorldCtx, arch: Archetype = Archetype.GRUNT) -> void:
	wave_tier = maxi(1, tier)
	archetype = arch
	team = 1
	bind_world(ctx)

	var tier_scale: float = float(wave_tier - 1)
	var hp_val: float = 160.0 + tier_scale * 42.0
	var def_val: float = 15.0 + tier_scale * 5.0
	var atk_val: float = 35.0 + tier_scale * 6.0
	var spd_val: float = 5.4
	var primary_col: Color = Color(0.54, 0.22, 0.20, 1.0)
	var accent_col: Color = Color(0.95, 0.42, 0.25, 1.0)
	var vis_scale: float = 1.0

	match arch:
		Archetype.RANGER:
			hp_val = 125.0 + tier_scale * 30.0
			spd_val = 6.2
			primary_col = Color(0.28, 0.18, 0.48, 1.0)
			accent_col = Color(0.75, 0.48, 1.0, 1.0)
		Archetype.BOSS:
			hp_val = 580.0 + tier_scale * 165.0
			def_val = 32.0 + tier_scale * 8.0
			atk_val = 55.0 + tier_scale * 10.0
			spd_val = 4.9
			primary_col = Color(0.32, 0.08, 0.12, 1.0)
			accent_col = Color(1.0, 0.78, 0.28, 1.0)
			vis_scale = 1.48

	move_speed = spd_val
	sprint_speed = spd_val * 1.3
	if attrs != null:
		attrs.base_hp = hp_val
		attrs.base_def = def_val
		attrs.base_atk = atk_val
		attrs.reset_pool()

	if visual != null:
		visual.scale = Vector3.ONE * vis_scale
	set_visual_tint(primary_col, accent_col)

	if ai_ctrl != null:
		ai_ctrl.configure_archetype(int(arch))
		ai_ctrl.possess(self)
		ai_ctrl.set_target(target_pawn)


func is_boss() -> bool:
	return archetype == Archetype.BOSS


func on_pool_despawn() -> void:
	super.on_pool_despawn()
	if ai_ctrl != null:
		ai_ctrl.set_target(null)
```

**res://game/lobby/lobby.gd**
```gdscript
class_name LobbyWorld
extends Node3D
## Live 3D Celestial Sanctum Lobby controller updating Showcase Pawn and Atmosphere in real time.

const LOBBY_UI_SCENE: PackedScene = preload("res://content/ui/lobby_ui.tscn")
const PAWN_SCENE: PackedScene = preload("res://content/prefabs/player_pawn.tscn")

@onready var _anchor: Marker3D = $ShowcaseAnchor
@onready var _pedestal: Node3D = $ShowcasePedestal
@onready var _atmos: AtmosphereRig = $AtmosphereRig

var _showcase_pawn: Pawn = null


func _ready() -> void:
	Input.set_mouse_mode(Input.MOUSE_MODE_VISIBLE)
	_spawn_showcase_pawn()

	var view: UIView = AOIApp.ui.open_view(LOBBY_UI_SCENE, AOIUI.Layer.BASE)
	var lui: LobbyUI = view as LobbyUI
	if lui != null:
		var _el: int = lui.loadout_updated.connect(_refresh_showcase_loadout)

	if AOIApp.config != null:
		var _es: int = AOIApp.config.setting_changed.connect(_on_setting_changed)


func _process(delta: float) -> void:
	if is_instance_valid(_pedestal):
		_pedestal.rotate_y(delta * 0.25)
	if is_instance_valid(_showcase_pawn) and _showcase_pawn.visual != null:
		_showcase_pawn.visual.rotation.y = sin(Time.get_ticks_msec() * 0.0008) * 0.35


func _exit_tree() -> void:
	if AOIApp.config != null and AOIApp.config.setting_changed.is_connected(_on_setting_changed):
		AOIApp.config.setting_changed.disconnect(_on_setting_changed)


func _spawn_showcase_pawn() -> void:
	if PAWN_SCENE == null or _anchor == null:
		return
	var node: Node = PAWN_SCENE.instantiate()
	if not (node is Pawn):
		node.queue_free()
		return

	var p: Pawn = node as Pawn
	p.process_mode = Node.PROCESS_MODE_DISABLED
	p.global_transform = _anchor.global_transform

	var cam_node: Node = p.get_node_or_null("CamRig")
	if cam_node != null:
		cam_node.queue_free()

	_anchor.get_parent().add_child(p)
	_showcase_pawn = p
	_refresh_showcase_loadout()


func _refresh_showcase_loadout() -> void:
	if not is_instance_valid(_showcase_pawn) or AOIApp.save == null:
		return
	var c_data: CharData = AOIApp.data.get_char(AOIApp.save.get_char_id())
	var w_data: WeaponData = AOIApp.data.get_weapon(AOIApp.save.get_weapon_id())
	_showcase_pawn.configure_loadout(c_data, w_data)


func _on_setting_changed(sec: String, key: String, val: Variant) -> void:
	if sec == "graphics" and key == "atmos" and _atmos != null:
		var idx: int = clampi(str(val).to_int(), 0, 2)
		match idx:
			1:
				_atmos.apply_preset(AtmosphereRig.Preset.JADE_DAYLIGHT)
			2:
				_atmos.apply_preset(AtmosphereRig.Preset.STORM_NIGHT)
			_:
				_atmos.apply_preset(AtmosphereRig.Preset.CELESTIAL_DUSK)
```

**res://data/tables/chars/char_qingyun.tres**
```ini
[gd_resource type="Resource" script_class="CharData" load_steps=2 format=3]

[ext_resource type="Script" path="res://data/schemas/char_data.gd" id="1_char"]

[resource]
script = ExtResource("1_char")
id = &"char_qingyun"
name_key = "CHAR_QINGYUN"
rarity = 3
base_hp = 1050.0
base_stam = 105.0
base_atk = 128.0
base_def = 90.0
move_speed = 7.2
sprint_speed = 10.6
flight_speed = 17.5
dash_cost = 20.0
default_weapon_id = &"wpn_spirit_repeater"
primary_color = Color(0.18, 0.36, 0.56, 1)
accent_color = Color(0.42, 0.92, 1, 1)
```

**res://data/locale/strings.json**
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
	"LBL_NEW_RECORD": "NEW REALM RECORD!",
	"BOSS_TITLE": "SANCTUM GUARDIAN",
	"ATMOS_DUSK": "Celestial Dusk",
	"ATMOS_DAY": "Jade Daylight",
	"ATMOS_STORM": "Thunderstorm Night",
	"HUD_SPRINT": "SPRINT",
	"HUD_JUMP": "JUMP",
	"HUD_DASH": "DASH",
	"HUD_FIRE": "FIRE",
	"HUD_AIM": "AIM",
	"HUD_RELOAD": "RELOAD",
	"HUD_FLIGHT": "FLIGHT",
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
	"LBL_NEW_RECORD": "KỶ LỤC ĐẠO LỘ MỚI!",
	"BOSS_TITLE": "TRẤN THỦ KHÔI LỖI",
	"ATMOS_DUSK": "Hoàng Hôn Tiên Cảnh",
	"ATMOS_DAY": "Bích Ngọc Ban Ngày",
	"ATMOS_STORM": "Đêm Bão Lôi Đình",
	"HUD_SPRINT": "CHẠY",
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
	"LBL_NEW_RECORD": "新記録達成！",
	"BOSS_TITLE": "聖域守護傀儡",
	"ATMOS_DUSK": "天界の黄昏",
	"ATMOS_DAY": "翡翠の白昼",
	"ATMOS_STORM": "雷鳴の嵐夜",
	"HUD_SPRINT": "疾走",
	"HUD_JUMP": "跳躍",
	"HUD_DASH": "瞬歩",
	"HUD_FIRE": "射撃",
	"HUD_AIM": "照準",
	"HUD_RELOAD": "装填",
	"HUD_FLIGHT": "御剣",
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
	"LBL_NEW_RECORD": "신기록 달성!",
	"BOSS_TITLE": "성역 수호자",
	"ATMOS_DUSK": "선계 황혼",
	"ATMOS_DAY": "비취 백주",
	"ATMOS_STORM": "뇌우 폭풍",
	"HUD_SPRINT": "질주",
	"HUD_JUMP": "점프",
	"HUD_DASH": "대시",
	"HUD_FIRE": "발사",
	"HUD_AIM": "조준",
	"HUD_RELOAD": "재장전",
	"HUD_FLIGHT": "어검",
	"HUD_SKILL": "만검",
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
	"LBL_NEW_RECORD": "刷新道途纪录！",
	"BOSS_TITLE": "镇境巨擘",
	"ATMOS_DUSK": "仙穹暮霭",
	"ATMOS_DAY": "碧玉晴空",
	"ATMOS_STORM": "玄雷夜雨",
	"HUD_SPRINT": "疾行",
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
config/version="0.2.0"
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
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":87,"key_label":0,"unicode":119,"location":0,"echo":false,"script":null)
]
}
move_backward={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":83,"key_label":0,"unicode":115,"location":0,"echo":false,"script":null)
]
}
move_left={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":65,"key_label":0,"unicode":97,"location":0,"echo":false,"script":null)
]
}
move_right={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":68,"key_label":0,"unicode":100,"location":0,"echo":false,"script":null)
]
}
jump={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":32,"key_label":0,"unicode":32,"location":0,"echo":false,"script":null)
]
}
sprint={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":4194325,"key_label":0,"unicode":0,"location":0,"echo":false,"script":null)
]
}
dash={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":81,"key_label":0,"unicode":113,"location":0,"echo":false,"script":null)
]
}
dodge={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":81,"key_label":0,"unicode":113,"location":0,"echo":false,"script":null)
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
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":86,"key_label":0,"unicode":118,"location":0,"echo":false,"script":null)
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
]
}
weapon_slot_1={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":49,"key_label":0,"unicode":49,"location":0,"echo":false,"script":null)
]
}
weapon_slot_2={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":50,"key_label":0,"unicode":50,"location":0,"echo":false,"script":null)
]
}
pause={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":4194305,"key_label":0,"unicode":0,"location":0,"echo":false,"script":null)
]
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

**res://content/prefabs/player_pawn.tscn**
```ini
[gd_scene load_steps=23 format=3]

[ext_resource type="Script" path="res://aoi/gameplay/pawn.gd" id="1_pawn"]
[ext_resource type="Script" path="res://aoi/gameplay/attrs.gd" id="2_attrs"]
[ext_resource type="Script" path="res://aoi/gameplay/fsm.gd" id="3_fsm"]
[ext_resource type="Script" path="res://game/pawn/states/state_move.gd" id="4_smove"]
[ext_resource type="Script" path="res://game/pawn/states/state_air.gd" id="5_sair"]
[ext_resource type="Script" path="res://game/pawn/states/state_dash.gd" id="6_sdash"]
[ext_resource type="Script" path="res://game/pawn/states/state_flight.gd" id="7_sflight"]
[ext_resource type="Script" path="res://game/pawn/states/state_dead.gd" id="8_sdead"]
[ext_resource type="Script" path="res://aoi/gameplay/cam_rig.gd" id="9_cam"]
[ext_resource type="Script" path="res://game/combat/weapon.gd" id="10_wpn"]
[ext_resource type="Script" path="res://aoi/gameplay/hurtbox.gd" id="11_hurt"]
[ext_resource type="Shader" path="res://assets/shaders/toon.gdshader" id="12_toon"]
[ext_resource type="Shader" path="res://assets/shaders/matcap.gdshader" id="13_matcap"]

[sub_resource type="CapsuleShape3D" id="CapsuleShape3D_body"]
radius = 0.4
height = 1.8

[sub_resource type="ShaderMaterial" id="ShaderMaterial_robe"]
resource_local_to_scene = true
shader = ExtResource("12_toon")
shader_parameter/tint_color = Color(0.18, 0.36, 0.56, 1)

[sub_resource type="CapsuleMesh" id="CapsuleMesh_robe"]
material = SubResource("ShaderMaterial_robe")
radius = 0.34
height = 1.25

[sub_resource type="ShaderMaterial" id="ShaderMaterial_armor"]
resource_local_to_scene = true
shader = ExtResource("13_matcap")
shader_parameter/tint_color = Color(0.42, 0.92, 1, 1)
shader_parameter/metallic_boost = 1.3

[sub_resource type="BoxMesh" id="BoxMesh_shoulders"]
material = SubResource("ShaderMaterial_armor")
size = Vector3(0.86, 0.24, 0.34)

[sub_resource type="ShaderMaterial" id="ShaderMaterial_head"]
shader = ExtResource("12_toon")
shader_parameter/tint_color = Color(0.95, 0.84, 0.76, 1)

[sub_resource type="SphereMesh" id="SphereMesh_head"]
material = SubResource("ShaderMaterial_head")
radius = 0.22
height = 0.44

[sub_resource type="BoxMesh" id="BoxMesh_sheath"]
material = SubResource("ShaderMaterial_armor")
size = Vector3(0.12, 1.3, 0.08)

[sub_resource type="CapsuleShape3D" id="CapsuleShape3D_hurt"]
radius = 0.46
height = 1.85

[node name="PlayerPawn" type="CharacterBody3D"]
collision_layer = 2
collision_mask = 1
script = ExtResource("1_pawn")

[node name="CollisionShape3D" type="CollisionShape3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0.9, 0)
shape = SubResource("CapsuleShape3D_body")

[node name="Visual" type="Node3D" parent="."]

[node name="RobeBody" type="MeshInstance3D" parent="Visual"]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0.72, 0)
layers = 2
mesh = SubResource("CapsuleMesh_robe")

[node name="Shoulders" type="MeshInstance3D" parent="Visual"]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 1.24, 0)
layers = 2
mesh = SubResource("BoxMesh_shoulders")

[node name="Head" type="MeshInstance3D" parent="Visual"]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 1.62, 0)
layers = 2
mesh = SubResource("SphereMesh_head")

[node name="SwordSheath" type="MeshInstance3D" parent="Visual"]
transform = Transform3D(0.939693, 0.34202, 0, -0.34202, 0.939693, 0, 0, 0, 1, 0.06, 1.12, 0.26)
layers = 2
mesh = SubResource("BoxMesh_sheath")

[node name="AttrSet" type="Node" parent="."]
script = ExtResource("2_attrs")

[node name="StateMachine" type="Node" parent="."]
script = ExtResource("3_fsm")
initial_state = NodePath("Move")
actor_path = NodePath("..")

[node name="Move" type="Node" parent="StateMachine"]
script = ExtResource("4_smove")

[node name="Air" type="Node" parent="StateMachine"]
script = ExtResource("5_sair")

[node name="Dash" type="Node" parent="StateMachine"]
script = ExtResource("6_sdash")

[node name="Flight" type="Node" parent="StateMachine"]
script = ExtResource("7_sflight")

[node name="Dead" type="Node" parent="StateMachine"]
script = ExtResource("8_sdead")

[node name="Weapon" type="Node3D" parent="."]
script = ExtResource("10_wpn")
muzzle = NodePath("Muzzle")

[node name="Muzzle" type="Marker3D" parent="Weapon"]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0.42, 1.35, -0.78)

[node name="Hurtbox3D" type="Area3D" parent="."]
collision_layer = 16
collision_mask = 8
script = ExtResource("11_hurt")
attrs = NodePath("../AttrSet")
invuln_sec = 0.08

[node name="CollisionShape3D" type="CollisionShape3D" parent="Hurtbox3D"]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0.92, 0)
shape = SubResource("CapsuleShape3D_hurt")

[node name="CamRig" type="Node3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 1.56, 0)
script = ExtResource("9_cam")

[node name="SpringArm3D" type="SpringArm3D" parent="CamRig"]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0.55, 0.18, 0)
collision_mask = 1
spring_length = 4.4

[node name="Camera3D" type="Camera3D" parent="CamRig/SpringArm3D"]
current = true
```

**res://content/prefabs/enemy_sentinel.tscn**
```ini
[gd_scene load_steps=19 format=3]

[ext_resource type="Script" path="res://game/world/enemy_sentinel.gd" id="1_enemy"]
[ext_resource type="Script" path="res://aoi/gameplay/attrs.gd" id="2_attrs"]
[ext_resource type="Script" path="res://aoi/gameplay/fsm.gd" id="3_fsm"]
[ext_resource type="Script" path="res://game/pawn/states/state_move.gd" id="4_smove"]
[ext_resource type="Script" path="res://game/pawn/states/state_air.gd" id="5_sair"]
[ext_resource type="Script" path="res://game/pawn/states/state_dead.gd" id="6_sdead"]
[ext_resource type="Script" path="res://aoi/gameplay/hurtbox.gd" id="7_hurt"]
[ext_resource type="Script" path="res://game/controller/ai_ctrl.gd" id="8_ai"]
[ext_resource type="Shader" path="res://assets/shaders/toon.gdshader" id="9_toon"]
[ext_resource type="Shader" path="res://assets/shaders/matcap.gdshader" id="10_matcap"]

[sub_resource type="CapsuleShape3D" id="CapsuleShape3D_col"]
radius = 0.45
height = 1.9

[sub_resource type="ShaderMaterial" id="ShaderMaterial_body"]
resource_local_to_scene = true
shader = ExtResource("9_toon")
shader_parameter/tint_color = Color(0.54, 0.22, 0.2, 1)

[sub_resource type="BoxMesh" id="BoxMesh_body"]
material = SubResource("ShaderMaterial_body")
size = Vector3(0.85, 1.25, 0.62)

[sub_resource type="ShaderMaterial" id="ShaderMaterial_crest"]
resource_local_to_scene = true
shader = ExtResource("10_matcap")
shader_parameter/tint_color = Color(0.95, 0.42, 0.25, 1)
shader_parameter/metallic_boost = 1.4

[sub_resource type="SphereMesh" id="SphereMesh_core"]
material = SubResource("ShaderMaterial_crest")
radius = 0.28
height = 0.56

[sub_resource type="BoxMesh" id="BoxMesh_wing"]
material = SubResource("ShaderMaterial_crest")
size = Vector3(1.35, 0.22, 0.28)

[sub_resource type="CapsuleShape3D" id="CapsuleShape3D_body_hurt"]
radius = 0.52
height = 1.4

[sub_resource type="SphereShape3D" id="SphereShape3D_head_hurt"]
radius = 0.34

[node name="EnemySentinel" type="CharacterBody3D"]
collision_layer = 4
collision_mask = 1
script = ExtResource("1_enemy")
team = 1
move_speed = 5.4

[node name="CollisionShape3D" type="CollisionShape3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0.95, 0)
shape = SubResource("CapsuleShape3D_col")

[node name="Visual" type="Node3D" parent="."]

[node name="BodyMesh" type="MeshInstance3D" parent="Visual"]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0.78, 0)
layers = 2
mesh = SubResource("BoxMesh_body")

[node name="HeadCrest" type="MeshInstance3D" parent="Visual"]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 1.66, 0)
layers = 2
mesh = SubResource("SphereMesh_core")

[node name="Shoulders" type="MeshInstance3D" parent="Visual"]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 1.28, 0)
layers = 2
mesh = SubResource("BoxMesh_wing")

[node name="AttrSet" type="Node" parent="."]
script = ExtResource("2_attrs")
base_hp = 160.0
base_atk = 35.0
base_def = 15.0

[node name="StateMachine" type="Node" parent="."]
script = ExtResource("3_fsm")
initial_state = NodePath("Move")
actor_path = NodePath("..")

[node name="Move" type="Node" parent="StateMachine"]
script = ExtResource("4_smove")

[node name="Air" type="Node" parent="StateMachine"]
script = ExtResource("5_sair")

[node name="Dead" type="Node" parent="StateMachine"]
script = ExtResource("6_sdead")

[node name="BodyHurtbox" type="Area3D" parent="."]
collision_layer = 16
collision_mask = 8
script = ExtResource("7_hurt")
attrs = NodePath("../AttrSet")
team = 1

[node name="CollisionShape3D" type="CollisionShape3D" parent="BodyHurtbox"]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0.78, 0)
shape = SubResource("CapsuleShape3D_body_hurt")

[node name="HeadHurtbox" type="Area3D" parent="."]
collision_layer = 16
collision_mask = 8
script = ExtResource("7_hurt")
attrs = NodePath("../AttrSet")
weakspot_mult = 2.0
team = 1

[node name="CollisionShape3D" type="CollisionShape3D" parent="HeadHurtbox"]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 1.66, 0)
shape = SubResource("SphereShape3D_head_hurt")

[node name="AICtrl" type="Node" parent="."]
script = ExtResource("8_ai")
```

**res://content/prefabs/range_target.tscn**
```ini
[gd_scene load_steps=13 format=3]

[ext_resource type="Script" path="res://game/world/range_target.gd" id="1_rt"]
[ext_resource type="Script" path="res://aoi/gameplay/attrs.gd" id="2_attrs"]
[ext_resource type="Script" path="res://aoi/gameplay/hurtbox.gd" id="3_hurt"]
[ext_resource type="Shader" path="res://assets/shaders/toon.gdshader" id="4_toon"]
[ext_resource type="Shader" path="res://assets/shaders/matcap.gdshader" id="5_matcap"]

[sub_resource type="ShaderMaterial" id="ShaderMaterial_post"]
shader = ExtResource("4_toon")
shader_parameter/tint_color = Color(0.24, 0.54, 0.66, 1)

[sub_resource type="BoxMesh" id="BoxMesh_board"]
material = SubResource("ShaderMaterial_post")
size = Vector3(1.1, 1.45, 0.25)

[sub_resource type="ShaderMaterial" id="ShaderMaterial_bull"]
shader = ExtResource("5_matcap")
shader_parameter/tint_color = Color(1, 0.78, 0.28, 1)
shader_parameter/metallic_boost = 1.4

[sub_resource type="SphereMesh" id="SphereMesh_head"]
material = SubResource("ShaderMaterial_bull")
radius = 0.26
height = 0.52

[sub_resource type="BoxMesh" id="BoxMesh_stand"]
material = SubResource("ShaderMaterial_post")
size = Vector3(0.24, 0.75, 0.24)

[sub_resource type="BoxShape3D" id="BoxShape3D_body"]
size = Vector3(1.15, 1.5, 0.36)

[sub_resource type="SphereShape3D" id="SphereShape3D_head"]
radius = 0.34

[node name="RangeTarget" type="Node3D"]
script = ExtResource("1_rt")

[node name="AttrSet" type="Node" parent="."]
script = ExtResource("2_attrs")
base_hp = 180.0
base_def = 10.0

[node name="Visual" type="Node3D" parent="."]

[node name="Stand" type="MeshInstance3D" parent="Visual"]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0.38, 0)
layers = 2
mesh = SubResource("BoxMesh_stand")

[node name="Board" type="MeshInstance3D" parent="Visual"]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 1.35, 0)
layers = 2
mesh = SubResource("BoxMesh_board")

[node name="Bullseye" type="MeshInstance3D" parent="Visual"]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 2.25, 0)
layers = 2
mesh = SubResource("SphereMesh_head")

[node name="BodyHurtbox" type="Area3D" parent="."]
collision_layer = 16
collision_mask = 8
script = ExtResource("3_hurt")
attrs = NodePath("../AttrSet")
team = 1

[node name="CollisionShape3D" type="CollisionShape3D" parent="BodyHurtbox"]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 1.35, 0)
shape = SubResource("BoxShape3D_body")

[node name="HeadHurtbox" type="Area3D" parent="."]
collision_layer = 16
collision_mask = 8
script = ExtResource("3_hurt")
attrs = NodePath("../AttrSet")
weakspot_mult = 2.0
team = 1

[node name="CollisionShape3D" type="CollisionShape3D" parent="HeadHurtbox"]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 2.25, 0)
shape = SubResource("SphereShape3D_head")
```

**res://content/ui/lobby_ui.tscn**
```ini
[gd_scene load_steps=3 format=3]

[ext_resource type="Script" path="res://game/lobby/lobby_ui.gd" id="1_lobby_ui"]
[ext_resource type="Script" path="res://aoi/ui/safe_area.gd" id="2_safe"]

[node name="LobbyUI" type="Control"]
layout_mode = 3
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
grow_horizontal = 2
grow_vertical = 2
mouse_filter = 2
script = ExtResource("1_lobby_ui")

[node name="TopShade" type="ColorRect" parent="."]
layout_mode = 1
anchors_preset = 10
anchor_right = 1.0
offset_bottom = 120.0
grow_horizontal = 2
mouse_filter = 2
color = Color(0.03, 0.05, 0.09, 0.58)

[node name="SafeArea" type="MarginContainer" parent="."]
layout_mode = 1
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
grow_horizontal = 2
grow_vertical = 2
mouse_filter = 2
theme_override_constants/margin_left = 28
theme_override_constants/margin_top = 24
theme_override_constants/margin_right = 28
theme_override_constants/margin_bottom = 24
script = ExtResource("2_safe")

[node name="Layout" type="VBoxContainer" parent="SafeArea"]
layout_mode = 2
mouse_filter = 2

[node name="HeaderBar" type="HBoxContainer" parent="SafeArea/Layout"]
layout_mode = 2
theme_override_constants/separation = 16

[node name="TitleCol" type="VBoxContainer" parent="SafeArea/Layout/HeaderBar"]
layout_mode = 2
size_flags_horizontal = 3

[node name="TitleLabel" type="Label" parent="SafeArea/Layout/HeaderBar/TitleCol"]
unique_name_in_owner = true
layout_mode = 2
theme_override_font_sizes/font_size = 42
text = "AOIVerse"

[node name="SubLabel" type="Label" parent="SafeArea/Layout/HeaderBar/TitleCol"]
unique_name_in_owner = true
layout_mode = 2
theme_override_colors/font_color = Color(0.94, 0.78, 0.44, 1)
theme_override_font_sizes/font_size = 18
text = "Celestial Sword Sanctum"

[node name="WalletPanel" type="PanelContainer" parent="SafeArea/Layout/HeaderBar"]
layout_mode = 2
size_flags_vertical = 4

[node name="GoldLabel" type="Label" parent="SafeArea/Layout/HeaderBar/WalletPanel"]
unique_name_in_owner = true
layout_mode = 2
theme_override_colors/font_color = Color(1, 0.85, 0.42, 1)
theme_override_font_sizes/font_size = 22
text = "Gold: 500"

[node name="SettingsButton" type="Button" parent="SafeArea/Layout/HeaderBar"]
unique_name_in_owner = true
custom_minimum_size = Vector2(150, 52)
layout_mode = 2
size_flags_vertical = 4
text = "SETTINGS"

[node name="MidBody" type="HBoxContainer" parent="SafeArea/Layout"]
layout_mode = 2
size_flags_vertical = 3
mouse_filter = 2

[node name="LeftLoadoutPanel" type="PanelContainer" parent="SafeArea/Layout/MidBody"]
custom_minimum_size = Vector2(400, 0)
layout_mode = 2
size_flags_vertical = 4

[node name="LoadoutBox" type="VBoxContainer" parent="SafeArea/Layout/MidBody/LeftLoadoutPanel"]
layout_mode = 2
theme_override_constants/separation = 12

[node name="CharSelectButton" type="Button" parent="SafeArea/Layout/MidBody/LeftLoadoutPanel/LoadoutBox"]
unique_name_in_owner = true
custom_minimum_size = Vector2(0, 56)
layout_mode = 2
text = "Cultivator: Qingyun"

[node name="CharStatsLabel" type="Label" parent="SafeArea/Layout/MidBody/LeftLoadoutPanel/LoadoutBox"]
unique_name_in_owner = true
layout_mode = 2
theme_override_colors/font_color = Color(0.55, 0.9, 1, 1)
theme_override_font_sizes/font_size = 16
text = "HP 1050 · ATK 128 · SPD 7.2"
horizontal_alignment = 1

[node name="WeaponSelectButton" type="Button" parent="SafeArea/Layout/MidBody/LeftLoadoutPanel/LoadoutBox"]
unique_name_in_owner = true
custom_minimum_size = Vector2(0, 56)
layout_mode = 2
text = "Spirit Armament: Spirit Repeater"

[node name="AtmosSelectButton" type="Button" parent="SafeArea/Layout/MidBody/LeftLoadoutPanel/LoadoutBox"]
unique_name_in_owner = true
custom_minimum_size = Vector2(0, 52)
layout_mode = 2
text = "Sky & Weather: Celestial Dusk"

[node name="CenterSpacer" type="Control" parent="SafeArea/Layout/MidBody"]
layout_mode = 2
size_flags_horizontal = 3
mouse_filter = 2

[node name="FooterBar" type="HBoxContainer" parent="SafeArea/Layout"]
layout_mode = 2
theme_override_constants/separation = 16

[node name="RecordPanel" type="PanelContainer" parent="SafeArea/Layout/FooterBar"]
layout_mode = 2
size_flags_vertical = 8

[node name="StatsLabel" type="Label" parent="SafeArea/Layout/FooterBar/RecordPanel"]
unique_name_in_owner = true
layout_mode = 2
theme_override_font_sizes/font_size = 18
text = "Best Wave: 0 | High Score: 0 | Constructs Slain: 0"

[node name="FooterSpacer" type="Control" parent="SafeArea/Layout/FooterBar"]
layout_mode = 2
size_flags_horizontal = 3
mouse_filter = 2

[node name="PlayButton" type="Button" parent="SafeArea/Layout/FooterBar"]
unique_name_in_owner = true
custom_minimum_size = Vector2(300, 72)
layout_mode = 2
theme_override_font_sizes/font_size = 24
text = "ENTER SANCTUM"
```

**res://content/ui/match_ui.tscn**
```ini
[gd_scene load_steps=7 format=3]

[ext_resource type="Script" path="res://game/match/match_ui.gd" id="1_match_ui"]
[ext_resource type="Script" path="res://aoi/ui/safe_area.gd" id="2_safe"]
[ext_resource type="Script" path="res://aoi/ui/joypad.gd" id="3_joy"]
[ext_resource type="Script" path="res://aoi/ui/combat_touch_btn.gd" id="4_cbtn"]
[ext_resource type="Script" path="res://aoi/ui/tactical_radar.gd" id="5_radar"]
[ext_resource type="Script" path="res://game/vfx/dmg_numbers.gd" id="6_dmg"]

[node name="MatchUI" type="Control"]
layout_mode = 3
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
grow_horizontal = 2
grow_vertical = 2
mouse_filter = 2
script = ExtResource("1_match_ui")

[node name="DamageNumbers" type="Control" parent="."]
unique_name_in_owner = true
layout_mode = 1
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
grow_horizontal = 2
grow_vertical = 2
mouse_filter = 2
script = ExtResource("6_dmg")

[node name="ReticleCenter" type="CenterContainer" parent="."]
layout_mode = 1
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
grow_horizontal = 2
grow_vertical = 2
mouse_filter = 2

[node name="Crosshair" type="Control" parent="ReticleCenter"]
unique_name_in_owner = true
custom_minimum_size = Vector2(64, 64)
layout_mode = 2
pivot_offset = Vector2(32, 32)
mouse_filter = 2

[node name="TopTick" type="ColorRect" parent="ReticleCenter/Crosshair"]
layout_mode = 0
offset_left = 31.0
offset_top = 12.0
offset_right = 33.0
offset_bottom = 22.0
mouse_filter = 2
color = Color(0.92, 0.98, 1, 0.9)

[node name="BottomTick" type="ColorRect" parent="ReticleCenter/Crosshair"]
layout_mode = 0
offset_left = 31.0
offset_top = 42.0
offset_right = 33.0
offset_bottom = 52.0
mouse_filter = 2
color = Color(0.92, 0.98, 1, 0.9)

[node name="LeftTick" type="ColorRect" parent="ReticleCenter/Crosshair"]
layout_mode = 0
offset_left = 12.0
offset_top = 31.0
offset_right = 22.0
offset_bottom = 33.0
mouse_filter = 2
color = Color(0.92, 0.98, 1, 0.9)

[node name="RightTick" type="ColorRect" parent="ReticleCenter/Crosshair"]
layout_mode = 0
offset_left = 42.0
offset_top = 31.0
offset_right = 52.0
offset_bottom = 33.0
mouse_filter = 2
color = Color(0.92, 0.98, 1, 0.9)

[node name="CenterDot" type="ColorRect" parent="ReticleCenter/Crosshair"]
layout_mode = 0
offset_left = 30.5
offset_top = 30.5
offset_right = 33.5
offset_bottom = 33.5
mouse_filter = 2
color = Color(1, 0.86, 0.45, 0.95)

[node name="HitMarker" type="Control" parent="ReticleCenter"]
unique_name_in_owner = true
custom_minimum_size = Vector2(48, 48)
layout_mode = 2
pivot_offset = Vector2(24, 24)
mouse_filter = 2

[node name="TL" type="ColorRect" parent="ReticleCenter/HitMarker"]
layout_mode = 0
offset_left = 11.0
offset_top = 11.0
offset_right = 13.0
offset_bottom = 21.0
rotation = -0.785398
mouse_filter = 2
color = Color(1, 1, 1, 1)

[node name="TR" type="ColorRect" parent="ReticleCenter/HitMarker"]
layout_mode = 0
offset_left = 35.0
offset_top = 11.0
offset_right = 37.0
offset_bottom = 21.0
rotation = 0.785398
mouse_filter = 2
color = Color(1, 1, 1, 1)

[node name="BL" type="ColorRect" parent="ReticleCenter/HitMarker"]
layout_mode = 0
offset_left = 11.0
offset_top = 37.0
offset_right = 13.0
offset_bottom = 47.0
rotation = -2.35619
mouse_filter = 2
color = Color(1, 1, 1, 1)

[node name="BR" type="ColorRect" parent="ReticleCenter/HitMarker"]
layout_mode = 0
offset_left = 35.0
offset_top = 37.0
offset_right = 37.0
offset_bottom = 47.0
rotation = 2.35619
mouse_filter = 2
color = Color(1, 1, 1, 1)

[node name="SafeArea" type="MarginContainer" parent="."]
layout_mode = 1
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
grow_horizontal = 2
grow_vertical = 2
mouse_filter = 2
theme_override_constants/margin_left = 20
theme_override_constants/margin_top = 14
theme_override_constants/margin_right = 20
theme_override_constants/margin_bottom = 18
script = ExtResource("2_safe")

[node name="RootVBox" type="VBoxContainer" parent="SafeArea"]
layout_mode = 2
mouse_filter = 2

[node name="TopBar" type="HBoxContainer" parent="SafeArea/RootVBox"]
layout_mode = 2
mouse_filter = 2
theme_override_constants/separation = 14

[node name="TacticalRadar" type="Control" parent="SafeArea/RootVBox/TopBar"]
unique_name_in_owner = true
custom_minimum_size = Vector2(132, 132)
layout_mode = 2
mouse_filter = 2
script = ExtResource("5_radar")

[node name="StatusStack" type="VBoxContainer" parent="SafeArea/RootVBox/TopBar"]
layout_mode = 2
size_flags_vertical = 4
mouse_filter = 2
theme_override_constants/separation = 6

[node name="HPRow" type="HBoxContainer" parent="SafeArea/RootVBox/TopBar/StatusStack"]
layout_mode = 2
theme_override_constants/separation = 8

[node name="HPBar" type="ProgressBar" parent="SafeArea/RootVBox/TopBar/StatusStack/HPRow"]
unique_name_in_owner = true
custom_minimum_size = Vector2(230, 22)
layout_mode = 2
value = 100.0
show_percentage = false

[node name="HPValueLabel" type="Label" parent="SafeArea/RootVBox/TopBar/StatusStack/HPRow"]
unique_name_in_owner = true
layout_mode = 2
theme_override_font_sizes/font_size = 16
text = "1050 / 1050"

[node name="StamBar" type="ProgressBar" parent="SafeArea/RootVBox/TopBar/StatusStack"]
unique_name_in_owner = true
custom_minimum_size = Vector2(230, 12)
layout_mode = 2
value = 100.0
show_percentage = false

[node name="PhaseLabel" type="Label" parent="SafeArea/RootVBox/TopBar/StatusStack"]
unique_name_in_owner = true
layout_mode = 2
theme_override_colors/font_color = Color(0.75, 0.88, 1, 0.9)
theme_override_font_sizes/font_size = 15
text = "SANCTUM IDLE"

[node name="TopSpacerLeft" type="Control" parent="SafeArea/RootVBox/TopBar"]
layout_mode = 2
size_flags_horizontal = 3
mouse_filter = 2

[node name="CenterTopStack" type="VBoxContainer" parent="SafeArea/RootVBox/TopBar"]
layout_mode = 2
size_flags_vertical = 4
mouse_filter = 2
theme_override_constants/separation = 6

[node name="MatchInfoRow" type="HBoxContainer" parent="SafeArea/RootVBox/TopBar/CenterTopStack"]
layout_mode = 2
alignment = 1
theme_override_constants/separation = 18

[node name="WaveLabel" type="Label" parent="SafeArea/RootVBox/TopBar/CenterTopStack/MatchInfoRow"]
unique_name_in_owner = true
layout_mode = 2
theme_override_colors/font_color = Color(1, 0.84, 0.45, 1)
theme_override_font_sizes/font_size = 22
text = "WAVE 0"

[node name="ScoreLabel" type="Label" parent="SafeArea/RootVBox/TopBar/CenterTopStack/MatchInfoRow"]
unique_name_in_owner = true
layout_mode = 2
theme_override_font_sizes/font_size = 22
text = "SCORE 0"

[node name="ComboLabel" type="Label" parent="SafeArea/RootVBox/TopBar/CenterTopStack/MatchInfoRow"]
unique_name_in_owner = true
layout_mode = 2
theme_override_colors/font_color = Color(0.45, 0.96, 1, 1)
theme_override_font_sizes/font_size = 20
text = "2x COMBO"

[node name="BossBarBox" type="VBoxContainer" parent="SafeArea/RootVBox/TopBar/CenterTopStack"]
unique_name_in_owner = true
layout_mode = 2
theme_override_constants/separation = 4

[node name="BossNameLabel" type="Label" parent="SafeArea/RootVBox/TopBar/CenterTopStack/BossBarBox"]
unique_name_in_owner = true
layout_mode = 2
theme_override_colors/font_color = Color(1, 0.56, 0.36, 1)
theme_override_font_sizes/font_size = 16
text = "SANCTUM GUARDIAN"
horizontal_alignment = 1

[node name="BossHPBar" type="ProgressBar" parent="SafeArea/RootVBox/TopBar/CenterTopStack/BossBarBox"]
unique_name_in_owner = true
custom_minimum_size = Vector2(360, 16)
layout_mode = 2
value = 100.0
show_percentage = false

[node name="TopSpacerRight" type="Control" parent="SafeArea/RootVBox/TopBar"]
layout_mode = 2
size_flags_horizontal = 3
mouse_filter = 2

[node name="RightTopStack" type="VBoxContainer" parent="SafeArea/RootVBox/TopBar"]
layout_mode = 2
size_flags_vertical = 4
theme_override_constants/separation = 6

[node name="TopActionRow" type="HBoxContainer" parent="SafeArea/RootVBox/TopBar/RightTopStack"]
layout_mode = 2
alignment = 2
theme_override_constants/separation = 10

[node name="TrialButton" type="Button" parent="SafeArea/RootVBox/TopBar/RightTopStack/TopActionRow"]
unique_name_in_owner = true
custom_minimum_size = Vector2(190, 46)
layout_mode = 2
text = "START WAVE TRIAL"

[node name="PauseButton" type="Button" parent="SafeArea/RootVBox/TopBar/RightTopStack/TopActionRow"]
unique_name_in_owner = true
custom_minimum_size = Vector2(56, 46)
layout_mode = 2
text = "II"

[node name="PerfLabel" type="Label" parent="SafeArea/RootVBox/TopBar/RightTopStack"]
unique_name_in_owner = true
layout_mode = 2
theme_override_colors/font_color = Color(0.8, 0.88, 0.94, 0.8)
theme_override_font_sizes/font_size = 14
text = "60 FPS | 0 DC"
horizontal_alignment = 2

[node name="MidSpacer" type="Control" parent="SafeArea/RootVBox"]
layout_mode = 2
size_flags_vertical = 3
mouse_filter = 2

[node name="BottomBar" type="HBoxContainer" parent="SafeArea/RootVBox"]
layout_mode = 2
mouse_filter = 2
theme_override_constants/separation = 16

[node name="LeftControls" type="VBoxContainer" parent="SafeArea/RootVBox/BottomBar"]
layout_mode = 2
size_flags_vertical = 8
mouse_filter = 2
theme_override_constants/separation = 8

[node name="SprintButton" type="Control" parent="SafeArea/RootVBox/BottomBar/LeftControls"]
unique_name_in_owner = true
custom_minimum_size = Vector2(88, 40)
layout_mode = 2
size_flags_horizontal = 4
script = ExtResource("4_cbtn")
label_text = "SPRINT"
accent_color = Color(0.42, 0.9, 1, 0.9)
circular = false

[node name="Joypad" type="Control" parent="SafeArea/RootVBox/BottomBar/LeftControls"]
unique_name_in_owner = true
custom_minimum_size = Vector2(210, 210)
layout_mode = 2
mouse_filter = 2
script = ExtResource("3_joy")

[node name="BottomCenter" type="VBoxContainer" parent="SafeArea/RootVBox/BottomBar"]
layout_mode = 2
size_flags_horizontal = 3
size_flags_vertical = 8
mouse_filter = 2
theme_override_constants/separation = 6

[node name="WeaponCard" type="PanelContainer" parent="SafeArea/RootVBox/BottomBar/BottomCenter"]
layout_mode = 2
size_flags_horizontal = 4

[node name="WeaponInfo" type="VBoxContainer" parent="SafeArea/RootVBox/BottomBar/BottomCenter/WeaponCard"]
layout_mode = 2
theme_override_constants/separation = 4

[node name="WeaponLabel" type="Label" parent="SafeArea/RootVBox/BottomBar/BottomCenter/WeaponCard/WeaponInfo"]
unique_name_in_owner = true
layout_mode = 2
theme_override_colors/font_color = Color(0.95, 0.85, 0.54, 1)
theme_override_font_sizes/font_size = 16
text = "Spirit Repeater"
horizontal_alignment = 1

[node name="AmmoLabel" type="Label" parent="SafeArea/RootVBox/BottomBar/BottomCenter/WeaponCard/WeaponInfo"]
unique_name_in_owner = true
layout_mode = 2
theme_override_font_sizes/font_size = 24
text = "32 / 160"
horizontal_alignment = 1

[node name="SlotRow" type="HBoxContainer" parent="SafeArea/RootVBox/BottomBar/BottomCenter"]
layout_mode = 2
alignment = 1
theme_override_constants/separation = 10

[node name="Slot1Button" type="Button" parent="SafeArea/RootVBox/BottomBar/BottomCenter/SlotRow"]
unique_name_in_owner = true
custom_minimum_size = Vector2(180, 40)
layout_mode = 2
theme_override_font_sizes/font_size = 14
text = "1 · Spirit Repeater"

[node name="Slot2Button" type="Button" parent="SafeArea/RootVBox/BottomBar/BottomCenter/SlotRow"]
unique_name_in_owner = true
custom_minimum_size = Vector2(180, 40)
layout_mode = 2
theme_override_font_sizes/font_size = 14
text = "2 · Jade Skybreaker"

[node name="RightCombatCluster" type="GridContainer" parent="SafeArea/RootVBox/BottomBar"]
layout_mode = 2
size_flags_vertical = 8
mouse_filter = 2
theme_override_constants/h_separation = 10
theme_override_constants/v_separation = 10
columns = 4

[node name="FlightButton" type="Control" parent="SafeArea/RootVBox/BottomBar/RightCombatCluster"]
unique_name_in_owner = true
custom_minimum_size = Vector2(84, 84)
layout_mode = 2
script = ExtResource("4_cbtn")
label_text = "FLIGHT"
accent_color = Color(0.38, 0.9, 1, 0.95)

[node name="SkillButton" type="Control" parent="SafeArea/RootVBox/BottomBar/RightCombatCluster"]
unique_name_in_owner = true
custom_minimum_size = Vector2(84, 84)
layout_mode = 2
script = ExtResource("4_cbtn")
label_text = "VOLLEY"
accent_color = Color(1, 0.78, 0.34, 0.95)

[node name="AimButton" type="Control" parent="SafeArea/RootVBox/BottomBar/RightCombatCluster"]
unique_name_in_owner = true
custom_minimum_size = Vector2(84, 84)
layout_mode = 2
script = ExtResource("4_cbtn")
label_text = "AIM"
accent_color = Color(0.74, 0.9, 1, 0.9)

[node name="ReloadButton" type="Control" parent="SafeArea/RootVBox/BottomBar/RightCombatCluster"]
unique_name_in_owner = true
custom_minimum_size = Vector2(84, 84)
layout_mode = 2
script = ExtResource("4_cbtn")
label_text = "RELOAD"
accent_color = Color(0.75, 0.82, 0.9, 0.85)

[node name="MeleeButton" type="Control" parent="SafeArea/RootVBox/BottomBar/RightCombatCluster"]
unique_name_in_owner = true
custom_minimum_size = Vector2(84, 84)
layout_mode = 2
script = ExtResource("4_cbtn")
label_text = "SLASH"
accent_color = Color(0.45, 0.95, 0.76, 0.92)

[node name="DashButton" type="Control" parent="SafeArea/RootVBox/BottomBar/RightCombatCluster"]
unique_name_in_owner = true
custom_minimum_size = Vector2(84, 84)
layout_mode = 2
script = ExtResource("4_cbtn")
label_text = "DASH"
accent_color = Color(0.55, 0.86, 1, 0.92)

[node name="JumpButton" type="Control" parent="SafeArea/RootVBox/BottomBar/RightCombatCluster"]
unique_name_in_owner = true
custom_minimum_size = Vector2(84, 84)
layout_mode = 2
script = ExtResource("4_cbtn")
label_text = "JUMP"
accent_color = Color(0.85, 0.92, 1, 0.9)

[node name="FireButton" type="Control" parent="SafeArea/RootVBox/BottomBar/RightCombatCluster"]
unique_name_in_owner = true
custom_minimum_size = Vector2(108, 108)
layout_mode = 2
script = ExtResource("4_cbtn")
label_text = "FIRE"
accent_color = Color(1, 0.56, 0.28, 0.98)
forward_look_drag = true
```

**res://content/ui/settings_ui.tscn**
```ini
[gd_scene load_steps=2 format=3]

[ext_resource type="Script" path="res://game/ui/settings_ui.gd" id="1_set"]

[node name="SettingsUI" type="Control"]
layout_mode = 3
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
grow_horizontal = 2
grow_vertical = 2
script = ExtResource("1_set")

[node name="Dimmer" type="ColorRect" parent="."]
layout_mode = 1
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
grow_horizontal = 2
grow_vertical = 2
color = Color(0.02, 0.03, 0.06, 0.72)

[node name="Center" type="CenterContainer" parent="."]
layout_mode = 1
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
grow_horizontal = 2
grow_vertical = 2

[node name="Panel" type="PanelContainer" parent="Center"]
custom_minimum_size = Vector2(580, 0)
layout_mode = 2

[node name="VBox" type="VBoxContainer" parent="Center/Panel"]
layout_mode = 2
theme_override_constants/separation = 12

[node name="SettingsTitleLabel" type="Label" parent="Center/Panel/VBox"]
unique_name_in_owner = true
layout_mode = 2
theme_override_colors/font_color = Color(0.98, 0.85, 0.48, 1)
theme_override_font_sizes/font_size = 28
text = "SYSTEM CONFIGURATION"
horizontal_alignment = 1

[node name="Grid" type="GridContainer" parent="Center/Panel/VBox"]
layout_mode = 2
theme_override_constants/h_separation = 18
theme_override_constants/v_separation = 10
columns = 2

[node name="TierLabel" type="Label" parent="Center/Panel/VBox/Grid"]
unique_name_in_owner = true
layout_mode = 2
size_flags_horizontal = 3
text = "Quality Preset"

[node name="TierButton" type="Button" parent="Center/Panel/VBox/Grid"]
unique_name_in_owner = true
custom_minimum_size = Vector2(240, 44)
layout_mode = 2
text = "HIGH"

[node name="AtmosLabel" type="Label" parent="Center/Panel/VBox/Grid"]
unique_name_in_owner = true
layout_mode = 2
size_flags_horizontal = 3
text = "Sky & Weather"

[node name="AtmosButton" type="Button" parent="Center/Panel/VBox/Grid"]
unique_name_in_owner = true
custom_minimum_size = Vector2(240, 44)
layout_mode = 2
text = "Celestial Dusk"

[node name="LangLabel" type="Label" parent="Center/Panel/VBox/Grid"]
unique_name_in_owner = true
layout_mode = 2
size_flags_horizontal = 3
text = "Language"

[node name="LangButton" type="Button" parent="Center/Panel/VBox/Grid"]
unique_name_in_owner = true
custom_minimum_size = Vector2(240, 44)
layout_mode = 2
text = "English"

[node name="MasterLabel" type="Label" parent="Center/Panel/VBox/Grid"]
unique_name_in_owner = true
layout_mode = 2
text = "Master Volume"

[node name="MasterSlider" type="HSlider" parent="Center/Panel/VBox/Grid"]
unique_name_in_owner = true
custom_minimum_size = Vector2(240, 28)
layout_mode = 2
max_value = 1.0
step = 0.05
value = 1.0

[node name="BgmLabel" type="Label" parent="Center/Panel/VBox/Grid"]
unique_name_in_owner = true
layout_mode = 2
text = "Music Volume"

[node name="BgmSlider" type="HSlider" parent="Center/Panel/VBox/Grid"]
unique_name_in_owner = true
custom_minimum_size = Vector2(240, 28)
layout_mode = 2
max_value = 1.0
step = 0.05
value = 0.75

[node name="SfxLabel" type="Label" parent="Center/Panel/VBox/Grid"]
unique_name_in_owner = true
layout_mode = 2
text = "SFX Volume"

[node name="SfxSlider" type="HSlider" parent="Center/Panel/VBox/Grid"]
unique_name_in_owner = true
custom_minimum_size = Vector2(240, 28)
layout_mode = 2
max_value = 1.0
step = 0.05
value = 1.0

[node name="SensLabel" type="Label" parent="Center/Panel/VBox/Grid"]
unique_name_in_owner = true
layout_mode = 2
text = "Look Sensitivity"

[node name="SensSlider" type="HSlider" parent="Center/Panel/VBox/Grid"]
unique_name_in_owner = true
custom_minimum_size = Vector2(240, 28)
layout_mode = 2
min_value = 0.2
max_value = 2.5
step = 0.05
value = 1.0

[node name="InvertYCheck" type="CheckButton" parent="Center/Panel/VBox"]
unique_name_in_owner = true
layout_mode = 2
text = "Invert Y Axis"

[node name="AimAssistCheck" type="CheckButton" parent="Center/Panel/VBox"]
unique_name_in_owner = true
layout_mode = 2
button_pressed = true
text = "Aim Assist"

[node name="CloseButton" type="Button" parent="Center/Panel/VBox"]
unique_name_in_owner = true
custom_minimum_size = Vector2(220, 52)
layout_mode = 2
size_flags_horizontal = 4
text = "CLOSE"
```

**res://content/ui/pause_ui.tscn**
```ini
[gd_scene load_steps=2 format=3]

[ext_resource type="Script" path="res://game/ui/pause_ui.gd" id="1_pause"]

[node name="PauseUI" type="Control"]
layout_mode = 3
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
grow_horizontal = 2
grow_vertical = 2
script = ExtResource("1_pause")

[node name="Dimmer" type="ColorRect" parent="."]
layout_mode = 1
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
grow_horizontal = 2
grow_vertical = 2
color = Color(0.02, 0.03, 0.06, 0.68)

[node name="Center" type="CenterContainer" parent="."]
layout_mode = 1
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
grow_horizontal = 2
grow_vertical = 2

[node name="Panel" type="PanelContainer" parent="Center"]
custom_minimum_size = Vector2(400, 0)
layout_mode = 2

[node name="Box" type="VBoxContainer" parent="Center/Panel"]
layout_mode = 2
theme_override_constants/separation = 14

[node name="PauseTitleLabel" type="Label" parent="Center/Panel/Box"]
unique_name_in_owner = true
layout_mode = 2
theme_override_colors/font_color = Color(0.98, 0.85, 0.48, 1)
theme_override_font_sizes/font_size = 28
text = "SANCTUM PAUSED"
horizontal_alignment = 1

[node name="ResumeButton" type="Button" parent="Center/Panel/Box"]
unique_name_in_owner = true
custom_minimum_size = Vector2(0, 54)
layout_mode = 2
text = "RESUME"

[node name="SettingsButton" type="Button" parent="Center/Panel/Box"]
unique_name_in_owner = true
custom_minimum_size = Vector2(0, 54)
layout_mode = 2
text = "SETTINGS"

[node name="RestartButton" type="Button" parent="Center/Panel/Box"]
unique_name_in_owner = true
custom_minimum_size = Vector2(0, 54)
layout_mode = 2
text = "RESTART TRIAL"

[node name="ExitButton" type="Button" parent="Center/Panel/Box"]
unique_name_in_owner = true
custom_minimum_size = Vector2(0, 54)
layout_mode = 2
text = "RETURN TO LOBBY"
```

**res://content/ui/confirm_ui.tscn**
```ini
[gd_scene load_steps=2 format=3]

[ext_resource type="Script" path="res://game/ui/confirm_ui.gd" id="1_conf"]

[node name="ConfirmUI" type="Control"]
layout_mode = 3
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
grow_horizontal = 2
grow_vertical = 2
script = ExtResource("1_conf")

[node name="Dimmer" type="ColorRect" parent="."]
layout_mode = 1
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
grow_horizontal = 2
grow_vertical = 2
color = Color(0.02, 0.03, 0.06, 0.74)

[node name="Center" type="CenterContainer" parent="."]
layout_mode = 1
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
grow_horizontal = 2
grow_vertical = 2

[node name="Panel" type="PanelContainer" parent="Center"]
custom_minimum_size = Vector2(460, 0)
layout_mode = 2

[node name="Box" type="VBoxContainer" parent="Center/Panel"]
layout_mode = 2
theme_override_constants/separation = 16

[node name="ConfirmTitleLabel" type="Label" parent="Center/Panel/Box"]
unique_name_in_owner = true
layout_mode = 2
theme_override_colors/font_color = Color(0.98, 0.85, 0.48, 1)
theme_override_font_sizes/font_size = 26
text = "CONFIRM"
horizontal_alignment = 1

[node name="ConfirmBodyLabel" type="Label" parent="Center/Panel/Box"]
unique_name_in_owner = true
layout_mode = 2
text = "Are you sure?"
horizontal_alignment = 1
autowrap_mode = 2

[node name="BtnRow" type="HBoxContainer" parent="Center/Panel/Box"]
layout_mode = 2
alignment = 1
theme_override_constants/separation = 16

[node name="ConfirmCancelButton" type="Button" parent="Center/Panel/Box/BtnRow"]
unique_name_in_owner = true
custom_minimum_size = Vector2(160, 50)
layout_mode = 2
text = "CANCEL"

[node name="ConfirmOkButton" type="Button" parent="Center/Panel/Box/BtnRow"]
unique_name_in_owner = true
custom_minimum_size = Vector2(160, 50)
layout_mode = 2
text = "CONFIRM"
```

**res://content/ui/trial_result_ui.tscn**
```ini
[gd_scene load_steps=2 format=3]

[ext_resource type="Script" path="res://game/ui/trial_result_ui.gd" id="1_res"]

[node name="TrialResultUI" type="Control"]
layout_mode = 3
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
grow_horizontal = 2
grow_vertical = 2
script = ExtResource("1_res")

[node name="Dimmer" type="ColorRect" parent="."]
layout_mode = 1
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
grow_horizontal = 2
grow_vertical = 2
color = Color(0.02, 0.03, 0.06, 0.78)

[node name="Center" type="CenterContainer" parent="."]
layout_mode = 1
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
grow_horizontal = 2
grow_vertical = 2

[node name="Panel" type="PanelContainer" parent="Center"]
custom_minimum_size = Vector2(460, 0)
layout_mode = 2

[node name="Box" type="VBoxContainer" parent="Center/Panel"]
layout_mode = 2
theme_override_constants/separation = 14

[node name="ResultTitleLabel" type="Label" parent="Center/Panel/Box"]
unique_name_in_owner = true
layout_mode = 2
theme_override_colors/font_color = Color(1, 0.52, 0.42, 1)
theme_override_font_sizes/font_size = 30
text = "SPIRIT SHATTERED"
horizontal_alignment = 1

[node name="RecordBadgeLabel" type="Label" parent="Center/Panel/Box"]
unique_name_in_owner = true
layout_mode = 2
theme_override_colors/font_color = Color(1, 0.86, 0.36, 1)
theme_override_font_sizes/font_size = 20
text = "NEW REALM RECORD!"
horizontal_alignment = 1

[node name="ResultSummaryLabel" type="Label" parent="Center/Panel/Box"]
unique_name_in_owner = true
layout_mode = 2
theme_override_font_sizes/font_size = 22
text = "WAVE: 0"
horizontal_alignment = 1

[node name="RestartButton" type="Button" parent="Center/Panel/Box"]
unique_name_in_owner = true
custom_minimum_size = Vector2(0, 56)
layout_mode = 2
text = "RESTART TRIAL"

[node name="ExitButton" type="Button" parent="Center/Panel/Box"]
unique_name_in_owner = true
custom_minimum_size = Vector2(0, 56)
layout_mode = 2
text = "RETURN TO LOBBY"
```

**res://content/worlds/lobby.tscn**
```ini
[gd_scene load_steps=11 format=3]

[ext_resource type="Script" path="res://game/lobby/lobby.gd" id="1_lobby"]
[ext_resource type="Script" path="res://aoi/gameplay/atmosphere.gd" id="2_atmos"]
[ext_resource type="Script" path="res://game/world/sanctum_builder.gd" id="3_sanctum"]
[ext_resource type="Environment" uid="uid://bbimf7o5sxbg4" path="res://content/env/default_env.tres" id="4_env"]
[ext_resource type="Shader" path="res://assets/shaders/matcap.gdshader" id="5_matcap"]
[ext_resource type="Shader" path="res://assets/shaders/energy.gdshader" id="6_energy"]

[sub_resource type="ShaderMaterial" id="ShaderMaterial_ped"]
shader = ExtResource("5_matcap")
shader_parameter/tint_color = Color(0.86, 0.76, 0.46, 1)
shader_parameter/metallic_boost = 1.4

[sub_resource type="CylinderMesh" id="CylinderMesh_ped"]
material = SubResource("ShaderMaterial_ped")
top_radius = 1.45
bottom_radius = 1.75
height = 0.36

[sub_resource type="ShaderMaterial" id="ShaderMaterial_ring"]
shader = ExtResource("6_energy")
shader_parameter/core_color = Color(0.92, 0.98, 1, 1)
shader_parameter/edge_color = Color(0.28, 0.85, 1, 0.8)

[sub_resource type="TorusMesh" id="TorusMesh_ring"]
material = SubResource("ShaderMaterial_ring")
inner_radius = 1.5
outer_radius = 1.72

[node name="LobbyWorld" type="Node3D"]
script = ExtResource("1_lobby")

[node name="WorldEnvironment" type="WorldEnvironment" parent="."]
environment = ExtResource("4_env")

[node name="DirectionalLight3D" type="DirectionalLight3D" parent="."]
transform = Transform3D(0.866025, -0.353553, 0.353553, 0, 0.707107, 0.707107, -0.5, -0.612372, 0.612372, 0, 14, 0)

[node name="AtmosphereRig" type="Node" parent="."]
script = ExtResource("2_atmos")
sun_path = NodePath("../DirectionalLight3D")
world_env_path = NodePath("../WorldEnvironment")

[node name="SanctumBuilder" type="Node3D" parent="."]
script = ExtResource("3_sanctum")

[node name="ShowcasePedestal" type="Node3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0.8, 0.18, 0)

[node name="PedestalDisc" type="MeshInstance3D" parent="ShowcasePedestal"]
mesh = SubResource("CylinderMesh_ped")

[node name="EnergyRing" type="MeshInstance3D" parent="ShowcasePedestal"]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0.22, 0)
mesh = SubResource("TorusMesh_ring")

[node name="ShowcaseAnchor" type="Marker3D" parent="."]
transform = Transform3D(0.939693, 0, 0.34202, 0, 1, 0, -0.34202, 0, 0.939693, 0.8, 0.36, 0)

[node name="LobbyCamera" type="Camera3D" parent="."]
transform = Transform3D(0.984808, 0.0301537, -0.17101, 0, 0.984808, 0.173648, 0.173648, -0.17101, 0.969846, -0.3, 1.95, 3.65)
fov = 52.0
current = true
```

**res://content/worlds/range.tscn**
```ini
[gd_scene load_steps=11 format=3]

[ext_resource type="Script" path="res://aoi/gameplay/world.gd" id="1_world"]
[ext_resource type="Script" path="res://game/match/match_mode.gd" id="2_mode"]
[ext_resource type="Script" path="res://aoi/gameplay/pool.gd" id="3_pool"]
[ext_resource type="Script" path="res://aoi/gameplay/ballistics.gd" id="4_ball"]
[ext_resource type="Script" path="res://game/controller/player_ctrl.gd" id="5_ctrl"]
[ext_resource type="PackedScene" path="res://content/prefabs/player_pawn.tscn" id="6_pawn"]
[ext_resource type="Script" path="res://aoi/gameplay/atmosphere.gd" id="7_atmos"]
[ext_resource type="Script" path="res://game/world/sanctum_builder.gd" id="8_sanctum"]
[ext_resource type="Script" path="res://game/vfx/vfx_mgr.gd" id="9_vfx"]
[ext_resource type="Environment" uid="uid://bbimf7o5sxbg4" path="res://content/env/default_env.tres" id="10_env"]

[node name="RangeWorld" type="Node3D"]

[node name="WorldEnvironment" type="WorldEnvironment" parent="."]
environment = ExtResource("10_env")

[node name="DirectionalLight3D" type="DirectionalLight3D" parent="."]
transform = Transform3D(0.866025, -0.353553, 0.353553, 0, 0.707107, 0.707107, -0.5, -0.612372, 0.612372, 0, 16, 0)

[node name="AtmosphereRig" type="Node" parent="."]
script = ExtResource("7_atmos")
sun_path = NodePath("../DirectionalLight3D")
world_env_path = NodePath("../WorldEnvironment")

[node name="SanctumBuilder" type="Node3D" parent="."]
script = ExtResource("8_sanctum")

[node name="VfxMgr" type="Node3D" parent="."]
script = ExtResource("9_vfx")

[node name="WorldCtx" type="Node" parent="."]
script = ExtResource("1_world")
mode_path = NodePath("MatchMode")
pool_path = NodePath("ObjectPool")
ballistics_path = NodePath("Ballistics")

[node name="MatchMode" type="Node" parent="WorldCtx"]
script = ExtResource("2_mode")
world_ctx = NodePath("..")
pawn_scene = ExtResource("6_pawn")
spawn_point = NodePath("../../SpawnPoint")
player_ctrl = NodePath("../PlayerCtrl")
actors_root = NodePath("../../Actors")
vfx_mgr = NodePath("../../VfxMgr")
atmos_rig = NodePath("../../AtmosphereRig")

[node name="ObjectPool" type="Node" parent="WorldCtx"]
script = ExtResource("3_pool")

[node name="Ballistics" type="Node3D" parent="WorldCtx"]
script = ExtResource("4_ball")

[node name="PlayerCtrl" type="Node" parent="WorldCtx"]
script = ExtResource("5_ctrl")

[node name="SpawnPoint" type="Marker3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0.2, 4)

[node name="Actors" type="Node3D" parent="."]
```

Vậy là toàn bộ **5/5 đợt** nâng cấp kiến trúc **AOIEngine & AOIVerse** đạt chuẩn AAA Mobile (`Godot 4.8-stable` + `GL Compatibility` + `Jolt Physics` + `Strict Static Typing = 2`) đã hoàn tất 100%:
- **Hệ thống Core & Boot**: `AOIApp`, `AOIFlow`, `AOIRegistry`, `AOILog` (file log + telemetry), `AOIConfig` (quality tier + resolution scale + MSAA), `AOISave` (atomic encrypted + SHA-256 + schema migration), `AOILocale` (5 ngôn ngữ), `AOIAudio` (BGM crossfade + 2D/3D SFX pools + synth cues), `AOIScene` (threaded loading).
- **Gameplay & Combat 3D**: `Pawn` + `StateMachine` (`Move`, `Air`, `Dash`, `Flight` dùng `Trail3D` của Godot 4.8 [3.1.1], `Dead`), `Ballistics` dùng `RenderingServer` MultiMesh + `intersect_ray_into()`, `Hitbox3D` / `Hurtbox3D` (weakspot 2x + I-frames), `CamRig` (shoulder offset, ADS zoom, sinusoidal trauma shake, recoil recovery, convergence raycast).
- **UI & Mobile Ergonomics**: `SafeArea` xoay ngang hai chiều (`sensor_landscape`), `Joypad` khóa touch index, `CombatTouchBtn` hỗ trợ **vừa giữ bắn vừa rê tâm ngắm bằng một ngón cái**, `TacticalRadar` xoay theo hướng nhìn, `DamageNumbers`, `BossHPBar`, `LobbyWorld` 3D showcase thời gian thực, `SettingsUI`, `PauseUI`, `ConfirmUI`, `TrialResultUI`.
- **Lưu ý nhỏ sau khi copy**: Mở Godot Editor để tự tạo các file `.uid` cho các script/scene mới thêm (`combat_touch_btn.gd`, `tactical_radar.gd`, `settings_ui.gd`, `pause_ui.gd`, `confirm_ui.gd`, `trial_result_ui.gd`) và chạy `res://tools/validator.gd` để xác nhận sạch 100% cảnh báo.
