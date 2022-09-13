CGにおけるBone/SkeltonとRobotのLink/Jointの最大公約数的な命名ルールと名前の予約  
ロボット関節を割り当てずともCG用のポイントを割り当てたりできるようやや多めに設定予定  

<img width="623" alt="bone" src="https://user-images.githubusercontent.com/8329123/189673380-2f12eedc-8706-4ef1-acca-31eba365a992.png">  

CG系ソフトとの対応表
|Meridian(joint)|Meridian(link)|骨の名称|Unity/VRM|Blender|UE4|
|:----|:----|:----|:----|:----|:----|
|c_basejoint|c_pelvis|骨盤|Hips|Hips|pelvis|
|l_hipjoint_yaw|l_upperleg_y|股関節1| | | |
|l_hipjoint_roll|l_upperleg_r|股関節2| | | |
|l_upperlegjoint_pitch|l_upperleg_p|左大腿骨|LeftUpperLeg|Left leg|thigh_l|
|l_kneejoint_pitch|l_knee_p|左膝| | | |
|l_lowerlegjoint_pitch|l_lowerleg_p|左脛骨|LeftLowerLeg|Left knee|calf_l|
|l_anklejoint_pitch|l_ankle_p|左踵p| | | |
|l_anklejoint_yaw|l_ankle_y|左踵y| | | |
|l_footjoint_roll|l_foot_r|左足・足根骨|LeftFoot|Left ankle|foot_l|
|l_toejoint_pitch|l_toe_p|左つま先・趾骨|LeftToes|Left toe|ball_l|
| | |　　| | | |
|c_spine1joint_roll|c_spine1_r|背骨1r|Spine|Spine|spline_01|
|c_spine1joint_pitch|c_spine1_p|背骨1p| | | |
|c_spine1joint_yaw|c_spine1_y|背骨1y| | | |
|c_spine2joint_roll|c_spine2_r|背骨2r| | |spline_02|
|c_spine2joint_pitch|c_spine2_p|背骨2p| | | |
|c_spine2joint_yaw|c_spine2_y|背骨2y| | | |
|c_chestjoint_yaw|c_chest_y|胸部y|Chest|Chest|spline_03|
|c_chestjoint_pitch|c_chest_p|胸部p| | | |
|c_chestjoint_roll|c_chest_r|胸部r| | | |
|l_scapulajoint_roll|l_scapula_r|肩甲骨部r|UpperChest|Upper Chest| |
|l_scapulajoint_pitch|l_scapula_p|肩甲骨部p| | | |
|l_scapulajoint_yaw|l_scapula_y|肩甲骨部y| | | |
| | |　　| | | |
|c_neckjoint_yaw|c_neck_y|首y|Neck|Neck|neck_01|
|c_neckjoint_pitch|c_neck_p|首p| | | |
|c_neckjoint_roll|c_neck_r|首r| | | |
|c_headjoint_yaw|c_head_y|頭y|Head|Head|head|
|c_headjoint_pitch|c_head_p|頭p| | | |
|c_headjoint_roll|c_head_r|頭r| | | |
|l_eyejoint_yaw|l_eye_y|左目y|LeftEye| | |
|l_eyejoint_pitch|l_eye_p|左目p| | | |
|l_eyejoint_roll|l_eye_r|左目r| | | |
|c_jawjoint_pitch|c_jaw_p|顎|Jaw| | |
| | |　　| | | |
|l_claviclejoint_yaw|l_clavicle_y|左鎖骨y| | | |
|l_claviclejoint_roll|l_clavicle_r|左鎖骨r| | | |
|l_shoulderjoint_pitch|l_shoulder_p|左肩p|LeftShoulder|Left shoulder|clavicle_l|
|l_upperarmjoint_roll|l_upperarm_r|左上腕r|LeftUpperArm|Left arm|upperarm_l|
|l_elbowjoint_yaw|l_elbow_y|左肘| | | |
|l_lowerarmjoint_pitch|l_lowerarm_p|左下腕|LeftLowerArm|Left elbow|lowerarm_l|
|l_wrist_yaw|l_wrist_y|左手首y|LeftHand|Left wrist|hand_l|
|l_wrist_pitch|l_wrist_p|左手首p| | | |
|l_palm_roll|l_hand_r/palm_r|左手r| | | |
|l_gripperjoint1|l_gripper1|左グリッパー1| | | |
| | |　　| | | |
|l_thumbjoint_1mp_pitch|l_thumb_1prox|左親指骨基節|LeftThumbProximal|Thumb0_L|thumb_01_l|
|l_thumbjoint_1mp_roll|l_thumb_1prox_r|左親指骨基節r| | | |
|l_thumbjoint_2pip_pitch|l_thumb_2mid|左親指骨中節|LeftThumbIntermediate|Thumb1_L|thumb_02_l|
|l_thumbjoint_3dip_pitch|l_thumb_3dis|左親指骨末節|LeftThumbDistal|Thumb2_L|thumb_03_l|
|l_indexjoint_1mp_pitch|l_index_1prox|左人差し指骨基節|LeftIndexProximal|IndexFinger1_L|index_01_l|
|l_indexjoint_1mp_roll|l_index_1prox_r|左人差し指骨基節r| | | |
|l_indexjoint_2pip_pitch|l_index_2mid|左人差し指骨中節|LeftIndexIntermediate|IndexFinger2_L|index_02_l|
|l_indexjoint_3dip_pitch|l_tindex_3dis|左人差し指骨末節|LeftIndexDistal|IndexFinger3_L|index_03_l|
|l_middlejoint_1mp_pitch|l_middle_1prox|左中指骨基節|LeftMiddleProximal|MiddleFinger1_L|middle_01_l|
|l_middlejoint_1mp_roll|l_middle_1prox_r|左中指骨基節r| | | |
|l_middlejoint_2pip_pitch|l_middle_2mid|左中指骨中節|LeftMiddleIntermediate|MiddleFinger2_L|middle_02_l|
|l_middlejoint_3dip_pitch|l_middle_3dis|左中指骨末節|LeftMiddleDistal|MiddleFinger3_L|middle_03_l|
|l_ringjoint_1mp_pitch|l_ring_1prox|左薬指骨基節|LeftRingProximal|RingFinger1_L|ring_01_l|
|l_ringjoint_1mp_roll|l_ring_1prox_r|左薬指骨基節r| | | |
|l_ringjoint_2pip_pitch|l_ring_2mid|左薬指骨中節|LeftRingIntermediate|RingFinger2_L|ring_02_l|
|l_ringjoint_3dip_pitch|l_ring_3dis|左薬指骨末節|LeftRingDistal|RingFinger3_L|ring_03_l|
|l_littlejoint_1mp_pitch|l_little_1prox|左小指骨基節|LeftLittleProximal|LittleFinger1_L|pinky_01_l|
|l_littlejoint_1mp_roll|l_little_1prox_r|左小指骨基節r| | | |
|l_littlejoint_2pip_pitch|l_little_2mid|左小指骨中節|LeftLittleIntermediate|LittleFinger2_L|pinky_02_l|
|l_littlejoint_3dip_pitch|l_little_3dis|左小指骨末節|LeftLittleDistal|LittleFinger3_L|pinky_03_l|
| | |　　| | | |
| | |区切りとなるボーン|LastBone| | |
| |base_link|基準となるリンク| | | |


顔表情や指、背骨の関節増など、倍ぐらいに増やします。（後回し）