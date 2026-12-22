# Contoh Rangkuman Parameter Effect (Sampel)

## gaussianblur.xml
- id: `com.alightcreative.effects.gaussianblur`
- name: `@am:string/effect_gaussianblur_name`
- kategori: `blur`
- tag: `blur,essentials,raster`
- parameter:
  - `spinner` `strength` | label=@am:string/effect_param_strength | default=0.15 | min=0.0 | max=2.0 | step=0.005
  - `texture` `inputImg` | srcType=content
  - `texture` `downImg` | srcType=buffer
  - `texture` `hblur` | srcType=buffer
  - `texture` `vblur` | srcType=buffer

## motionblur.xml
- id: `com.alightcreative.effects.motionblur`
- name: `@am:string/effect_mblur_name`
- kategori: `blur`
- tag: `blur,auto,essentials,raster`
- parameter:
  - `texture` `inputImg` | srcType=content
  - `slider` `tune` | label=@am:string/effect_param_tune | default=1.0 | min=0.0 | max=4.0 | step=0.1
  - `switch` `usePos` | label=@am:string/effect_param_position | default=true
  - `switch` `useScale` | label=@am:string/effect_param_scale | default=true
  - `switch` `useAngle` | label=@am:string/effect_param_angle | default=true

## transform.xml
- id: `com.alightcreative.effects.transform`
- name: `@am:string/effect_raster_transform_name`
- kategori: `transform`
- tag: `transform,raster`
- parameter:
  - `texture` `inputImg` | srcType=content
  - `spinner` `scale` | label=@am:string/effect_param_scale | default=1 | min=0.01 | max=50.0 | step=0.01
  - `spinner` `angle` | label=@am:string/effect_param_angle | default=0.0 | min=0.0 | max=3600.0 | step=0.5 | type=angle
  - `point` `offset` | label=@am:string/effect_param_offset
  - `switch` `maskToLayer` | label=@am:string/effect_param_masktolayer | default=false
  - `spinner` `alpha` | label=@am:string/effect_param_alpha | default=1.0 | min=0 | max=1 | step=0.01 | type=percent
  - `spinner` `fill` | label=@am:string/effect_param_fill | default=0.0 | min=0.0 | max=1.0 | step=0.01 | type=percent
  - `selector` `sample` | label=@am:string/effect_param_sampling | default=1

## turbulentdisplace.xml
- id: `com.alightcreative.effects.turbulentdisplace`
- name: `@am:string/effect_turbulentdisplace_name`
- kategori: `distort`
- tag: ``
- parameter:
  - `texture` `inputImg` | srcType=content
  - `point` `parr` | label=@am:string/effect_param_parallax
  - `point` `position` | label=@am:string/effect_param_offset
  - `spinner` `intensity` | label=@am:string/effect_param_strength | default=0.25 | min=0.0 | max=2.5 | step=0.001
  - `spinner` `evolution` | label=@am:string/effect_param_evolution | default=0.0 | min=-50 | max=50 | step=0.01
  - `selector` `direction` | label=@am:string/effect_param_direction | default=3
  - `spinner` `scale` | label=@am:string/effect_param_scale | default=1.0 | min=0.01 | max=50.0 | step=0.01
  - `spinner` `stretch` | label=@am:string/effect_param_stretch | default=0.0 | min=-50.0 | max=50.0 | step=0.01
  - `spinner` `scale` | label=@am:string/effect_param_scale | default=1.0 | min=0.1 | max=50.0 | step=0.01
  - `spinner` `seed` | label=@am:string/effect_param_seed | default=0.0 | min=0.0 | max=5.0 | step=0.01
  - `switch` `screenSpace` | label=@am:string/effect_param_screenspace | default=false
  - `slider` `octaves` | label=@am:string/effect_param_octaves | default=6 | min=1 | max=9 | step=1 | type=integer
  - `spinner` `offs` | label=@am:string/effect_param_offset | default=0.0 | min=-1 | max=1 | step=0.001

## wavewarp.xml
- id: `com.alightcreative.effects.wavewarp`
- name: `@string/name`
- kategori: `distort`
- tag: ``
- parameter:
  - `texture` `inputImg` | srcType=content
  - `slider` `yspace` | label=Y Spacing | default=20.0 | min=1.0 | max=100.0
  - `slider` `yamp` | label=Y Amplitude | default=10.0 | min=0.0 | max=100.0
  - `slider` `xspace` | label=X Spacing | default=20.0 | min=1.0 | max=100.0
  - `slider` `xamp` | label=X Amplitude | default=10.0 | min=0.0 | max=100.0
  - `slider` `phase` | label=Phase | default=0 | min=0 | max=1000.0

## spin.xml
- id: `com.alightcreative.effects.spin`
- name: `@am:string/effect_spin_name`
- kategori: `transform`
- tag: `trasform,auto,propAdjust,parenting,camera`
- parameter:
  - `spinner` `rpm` | label=@am:string/effect_param_rpm | default=60.0 | min=-3600.0 | max=3600.0 | step=1 | type=rpm

## shake.xml
- id: `com.alightcreative.effects.shake`
- name: `@am:string/effect_shake_name`
- kategori: `transform`
- tag: `transform,auto,shake,propAdjust`
- parameter:
  - `spinner` `mag` | label=@am:string/effect_param_mag | default=50 | min=0 | max=2000 | step=1
  - `spinner` `speed` | label=@am:string/effect_param_speed | default=1 | min=0 | max=2000 | step=0.01
  - `spinner` `evolution` | label=@am:string/effect_param_evolution | default=0 | min=0 | max=2000 | step=0.01
  - `spinner` `seed` | label=@am:string/effect_param_seed | default=0 | min=0 | max=5 | step=0.01
  - `spinner` `angle` | label=@am:string/effect_param_angle | default=45.0 | min=0.0 | max=3600.0 | step=0.5 | type=angle
  - `spinner` `slack` | label=@am:string/effect_param_slack | default=0.25 | min=0 | max=1 | step=0.01 | type=percent

## glow.xml
- id: `com.alightcreative.glow`
- name: `@am:string/effect_glow_name`
- kategori: `drawing`
- tag: `drawing,edge,neon,classic,raster`
- parameter:
  - `texture` `inputImg` | srcType=content
  - `texture` `comp` | srcType=comp
  - `texture` `xDistBuf` | srcType=buffer
  - `spinner` `radius` | label=@am:string/effect_param_radius | default=100.0 | min=0.0 | max=400.0 | step=0.1
  - `spinner` `alpha` | label=@am:string/effect_param_alpha | default=0.75 | min=0.0 | max=1.0 | step=0.01 | type=percent
  - `spinner` `hardness` | label=@am:string/effect_param_hardness | default=0.5 | min=0.0 | max=1.0 | step=0.01
  - `color` `color` | label=@am:string/effect_param_color | default=#FFFFFFAA
  - `selector` `blendMode` | label=@am:string/effect_param_blendmode | default=2
  - `slider` `quality` | label=Quality | default=10.0 | min=1.0 | max=10.0

## spherize.xml
- id: `com.alightcreative.effects.spherize`
- name: `@am:string/effect_spherize_name`
- kategori: `3d`
- tag: `3d,lighting,raster`
- parameter:
  - `texture` `inputImg` | srcType=content
  - `orient` `orient` | label=@am:string/effect_param_orientation
  - `spinner` `repeatx` | label=@am:string/effect_param_repeat_x | default=1 | min=0.01 | max=20.0 | step=0.01
  - `spinner` `repeaty` | label=@am:string/effect_param_repeat_y | default=1 | min=0.01 | max=20.0 | step=0.01
  - `spinner` `scale` | label=@am:string/effect_param_scale | default=1 | min=0.01 | max=20.0 | step=0.01
  - `switch` `mirror` | label=@am:string/effect_param_mirror | default=false
  - `spinner` `zdist` | label=@am:string/effect_param_distance | default=0 | min=-10.0 | max=10.0 | step=0.01
  - `switch` `enableLight` | label=@am:string/effect_param_lighting_enable | default=true
  - `spinner` `lightIntensity` | label=@am:string/effect_param_intensity | default=1.0 | min=0 | max=2 | step=0.001 | type=percent
  - `color` `lightColor` | label=@am:string/effect_param_color | default=#FFFFFFFF
  - `point` `lightDir` | label=@am:string/effect_param_direction | default=75,-75
  - `spinner` `lightDepth` | label=@am:string/effect_param_elevation | default=200 | min=-300 | max=300 | step=1
  - `point` `rot` | label=Rotation
  - `color` `oldcolor` | label=@am:string/effect_param_color_replace | default=#FFFF0000
  - `color` `newcolor` | label=@am:string/effect_param_color_new | default=#FF0000FF
  - `spinner` `feather` | label=@am:string/effect_param_feather | default=.25 | min=0.0 | max=2.0 | step=0.01 | type=percent

