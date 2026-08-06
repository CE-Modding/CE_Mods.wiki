## CE - Aviation Munitions - Hardpoint #define's

### Updated 06/08/2026

#### AA
  -  #define		AA_ALL				AA_LR, AA_SR <br>
  -  #define		AA_LR				[#include "\CE_Aviation_Munitions\CE_AvMunitions_Hardpoint_Overhaul\zzLongDefines\AA_LR.hpp"](CE-AvMunitions_HPD_AALR) <br>
  -  #define		AA_SR				[#include "\CE_Aviation_Munitions\CE_AvMunitions_Hardpoint_Overhaul\zzLongDefines\AA_SR.hpp"](CE-AvMunitions_HPD_AASR) <br>
  -  #define		AA_LR_Int			"B_AMRAAM_D_INT","B_USAF_AIM_120_Int","RHS_HP_aim120_int" <br>

#### AGM
  -  #define		AGM_ALL				AGM_LR_ALL, AGM_SR_ALL <br>
  -  #define		AGM_LR_ALL			AGM_LR_GPS, AGM_LR_HARM, AGM_LR_LSR, AGM_LR_RDR <br>
  -  #define		AGM_SR_ALL			AGM_SR_HARM, AGM_SR_IR, AGM_SR_LSR, AGM_SR_RDR, AGM_SR_TV <br>
  -  #define		AGM_LR_GPS			"CE_AGM_LR_GPS_Hardpoint" <br>
  -  #define		AGM_LR_HARM			"CE_AGM_LR_HARM_Hardpoint" <br>
  -  #define		AGM_LR_LSR			"CE_AGM_LR_LSR_Hardpoint" <br>
  -  #define		AGM_LR_RDR			"CE_AGM_LR_RDR_Hardpoint" <br>
  -  #define		AGM_SR_HARM			"CE_AGM_SR_HARM_Hardpoint" <br>
  -  #define		AGM_SR_IR			"CE_AGM_SR_IR_Hardpoint","B_MISSILE_AGM65D","B_MISSILE_2AGM65D","B_MISSILE_3AGM65D" <br>
  -  #define		AGM_SR_LSR			"CE_AGM_SR_LSR_Hardpoint","B_MISSILE_AGM65E","B_MISSILE_2AGM65E" <br>
  -  #define		AGM_SR_RDR			"CE_AGM_SR_RDR_Hardpoint","B_MISSILE_AGM65K","B_MISSILE_2AGM65K" <br>
  -  #define		AGM_SR_TV			"CE_AGM_SR_TV_Hardpoint","RHS_HP_AGM65","RHS_HP_AGM65_3x" <br>

#### Rocket Pods
  -  #define		RK_ALL				RK_LSR_ALL, RK_DB_ALL <br>
  -  #define		RK_LSR_ALL			RK_DAGR, RK_APKWS, RK_Zuni_LSR <br>
  -  #define		RK_DB_ALL			RK_Hydra, RK_Zuni, RK_NP <br>
  -  #define		RK_NP				"CE_RocketPod_NPM_Hardpoint" <br>
  -  #define		RK_Hydra			"CE_RocketPod_Hydra_Hardpoint","RHS_HP_HYDRA_USAF","RHS_HP_HYDRA_USAF_3x" <br>
  -  #define		RK_DAGR				"CE_RocketPod_DAGR_Hardpoint", "DAGR" <br>
  -  #define		RK_APKWS			"CE_RocketPod_APKWS_Hardpoint" <br>
  -  #define		RK_Zuni				[#include "\CE_Aviation_Munitions\CE_AvMunitions_Hardpoint_Overhaul\zzLongDefines\RK_Zuni.hpp"](CE-AvMunitions_HPD_RKZU) <br>
  -  #define		RK_Zuni_LSR			"CE_RocketPod_Zuni_LSR_Hardpoint" <br>

#### Gun Pods	
  -  #define		GP_ALL				GP_Small_ALL, GP_Big, GP_GAU <br>
  -  #define		GP_Basic_ALL		GP_Basic, GP_Mortar, GP_GL <br>
  -  #define		GP_Small_ALL		GP_Basic, GP_Mortar, GP_GL, GP_M134 <br>
  -  #define		GP_M134				"CE_Minigun_Hardpoint" <br>
  -  #define		GP_Mortar			"CE_MortarCannon_Hardpoint" <br>
  -  #define		GP_Basic			"CE_BasicCannon_Hardpoint","UK3CB_BAF_M621_PYLON_GUNPOD" <br>
  -  #define		GP_Big				"CE_ArtyCannon_Hardpoint" <br>
  -  #define		GP_GAU				"CE_GAU19_Hardpoint" <br>
  -  #define		GP_GL				"CE_GrenadeLauncher_Hardpoint" <br>

#### Bombs	
  -  #define		B_ALL				B_500lb_ALL + B_1000lb_ALL + B_2000lb_ALL + B_CBU + B_CBU_NP <br>
  -  #define		B_Rack_ALL			B_500lb_Rack_ALL + B_1000lb_Rack_ALL + B_2000lb_Rack_ALL + B_CBU_Rack + B_CBU_NP_Rack <br>
  -  #define		B_NoSmrt_ALL		B_500lb + B_500lb_NP + B_1000lb + B_1000lb_NP + B_2000lb + B_2000lb_NP + B_CBU + B_CBU_NP <br>
  -  #define		B_NoSmrt_Rack_ALL	B_500lb_Rack + B_500lb_NP_Rack + B_1000lb_Rack + B_1000lb_NP_Rack + B_2000lb_Rack + B_2000lb_NP_Rack + B_CBU_Rack + B_CBU_NP_Rack <br>
  -  #define		B_500lb_ALL			B_500lb + B_500lb_GPS + B_500lb_IR + B_500lb_LSR + B_500lb_RDR + B_500lb_NP <br>
  -  #define		B_500lb_Rack_ALL	B_500lb_Rack + B_500lb_GPS_Rack + B_500lb_IR_Rack + B_500lb_LSR_Rack + B_500lb_RDR_Rack + B_500lb_NP_Rack <br>
  -  #define		B_1000lb_ALL		B_1000lb + B_1000lb_GPS + B_1000lb_IR + B_1000lb_LSR + B_1000lb_RDR + B_1000lb_NP <br>
  -  #define		B_1000lb_Rack_ALL	B_1000lb_Rack + B_1000lb_GPS_Rack + B_1000lb_IR_Rack + B_1000lb_LSR_Rack + B_1000lb_RDR_Rack + B_1000lb_NP_Rack <br>
  -  #define		B_2000lb_ALL		B_2000lb + B_2000lb_GPS + B_2000lb_IR + B_2000lb_LSR + B_2000lb_RDR + B_2000lb_NP <br>
  -  #define		B_2000lb_Rack_ALL	B_2000lb_Rack + B_2000lb_GPS_Rack + B_2000lb_IR_Rack + B_2000lb_LSR_Rack + B_2000lb_RDR_Rack + B_2000lb_NP_Rack <br>
  -  #define		B_500lb				"CE_Bomb_500lbs_DB_Hardpoint","RHS_HP_BOMB_500","B_BOMB_MK82" <br>
  -  #define		B_500lb_Rack		"CE_Bomb_500lbs_DB_Rack_Hardpoint","RHS_HP_BOMB_500_3x","B_BOMB_3MK82" <br>
  -  #define		B_500lb_GPS			"CE_Bomb_500lbs_GPS_Hardpoint","RHS_HP_JDAM_500" <br>
  -  #define		B_500lb_GPS_Rack	"CE_Bomb_500lbs_GPS_Rack_Hardpoint","RHS_HP_JDAM_500_3x" <br>
  -  #define		B_500lb_IR			"CE_Bomb_500lbs_IR_Hardpoint" <br>
  -  #define		B_500lb_IR_Rack		"CE_Bomb_500lbs_IR_Rack_Hardpoint" <br>
  -  #define		B_500lb_LSR			"CE_Bomb_500lbs_LSR_Hardpoint","RHS_HP_LGB_500" <br>
  -  #define		B_500lb_LSR_Rack	"CE_Bomb_500lbs_LSR_Rack_Hardpoint","RHS_HP_LGB_500_3x" <br>
  -  #define		B_500lb_RDR			"CE_Bomb_500lbs_RDR_Hardpoint" <br>
  -  #define		B_500lb_RDR_Rack	"CE_Bomb_500lbs_RDR_Rack_Hardpoint" <br>
  -  #define		B_500lb_NP			"CE_Bomb_500lbs_NPM_DB_Hardpoint" <br>
  -  #define		B_500lb_NP_Rack		"CE_Bomb_500lbs_NPM_DB_Rack_Hardpoint" <br>
  -  #define		B_1000lb			"CE_Bomb_1000lbs_DB_Hardpoint","RHS_HP_BOMB_1000" <br>
  -  #define		B_1000lb_Rack		"CE_Bomb_1000lbs_DB_Rack_Hardpoint","RHS_HP_BOMB_1000_3x" <br>
  -  #define		B_1000lb_GPS		"CE_Bomb_1000lbs_GPS_Hardpoint","RHS_HP_JDAM_1000" <br>
  -  #define		B_1000lb_GPS_Rack	"CE_Bomb_1000lbs_GPS_Rack_Hardpoint","RHS_HP_JDAM_1000" <br>
  -  #define		B_1000lb_LSR		"CE_Bomb_1000lbs_LSR_Hardpoint","RHS_HP_LGB_1000_3x" <br>
  -  #define		B_1000lb_LSR_Rack	"CE_Bomb_1000lbs_LSR_Rack_Hardpoint","RHS_HP_LGB_1000_3x" <br>
  -  #define		B_1000lb_NP			"CE_Bomb_1000lbs_NPM_DB_Hardpoint" <br>
  -  #define		B_1000lb_NP_Rack	"CE_Bomb_1000lbs_NPM_DB_Rack_Hardpoint" <br>
  -  #define		B_2000lb			"CE_Bomb_2000lbs_DB_Hardpoint" <br>
  -  #define		B_2000lb_Rack		"CE_Bomb_2000lbs_DB_Rack_Hardpoint" <br>
  -  #define		B_2000lb_GPS		"CE_Bomb_2000lbs_GPS_Hardpoint" <br>
  -  #define		B_2000lb_GPS_Rack	"CE_Bomb_2000lbs_GPS_Rack_Hardpoint" <br>
  -  #define		B_2000lb_LSR		"CE_Bomb_2000lbs_LSR_Hardpoint" <br>
  -  #define		B_2000lb_LSR_Rack	"CE_Bomb_2000lbs_LSR_Rack_Hardpoint" <br>
  -  #define		B_2000lb_NP			"CE_Bomb_2000lbs_NPM_DB_Hardpoint" <br>
  -  #define		B_2000lb_NP_Rack	"CE_Bomb_2000lbs_NPM_DB_Rack_Hardpoint" <br>
	
#### Cluster Bombs	
  -  #define		B_CBU				[#include "\CE_Aviation_Munitions\CE_AvMunitions_Hardpoint_Overhaul\zzLongDefines\B_CBU.hpp"](CE-AvMunitions_HPD_CBU) <br>
  -  #define		B_CBU_Rack			[#include "\CE_Aviation_Munitions\CE_AvMunitions_Hardpoint_Overhaul\zzLongDefines\B_CBU_Rack.hpp"](CE-AvMunitions_HPD_CBUR) <br>
  -  #define		B_CBU_NP			"CE_Bomb_Cluster_NPM_Hardpoint" <br>
  -  #define		B_CBU_NP_Rack		"CE_Bomb_Cluster_NPM_Rack_Hardpoint" <br>

#### Others	
  -  #define		ECM_ALL				"CE_ECM_Hardpoint","RHS_HP_ECM" <br>
  -  #define		RHS_MELB_Gen		"RHS_HP_MELB" <br>
  -  #define		RHS_MELB_M134		"RHS_HP_MELB_M134" <br>
  -  #define		CE_Meme				"CE_Meme_Munitions_Hardpoint" <br>

#### SCI-FI
  -  #define		SCI_All				SCI_Small, SCI_Medium, SCI_Large, SCI_Huge <br>
  -  #define		SCI_Small			"CE_SCIFI_SmallCannon_Hardpoint" <br>
  -  #define		SCI_Medium			"CE_SCIFI_MediumCannon_Hardpoint" <br>
  -  #define		SCI_Large			"CE_SCIFI_LargeCannon_Hardpoint" <br>
  -  #define		SCI_Huge			"CE_SCIFI_HugeCannon_Hardpoint" <br>
	
	
#### OPFOR	
  -  #define		OPF_ALL				OPF_B_ALL, OPF_RK_ALL, OPF_AA_ALL, OPF_AGM_ALL <br>
  -  #define		OPF_LR_ALL			OPF_B_1000lb, OPF_B_500lb, OPF_RK_ALL, OPF_AA_LR, OPF_AGM_LR_ALL <br>
  -  #define		OPF_SR_ALL			OPF_B_100lb, OPF_B_250lb, OPF_B_500lb, OPF_RK_ALL, OPF_AA_SR, OPF_AGM_SR_ALL <br>
  -  #define		OPF_B_ALL			OPF_B_100lb, OPF_B_250lb, OPF_B_500lb, OPF_B_1000lb <br>
  -  #define		OPF_B_100lb			"RHS_HP_FAB100","RHS_HP_FAB100_MBD3_U6","RHS_HP_FAB100_BD3_UMK2A","RHS_HP_FAB100_MBD3_U4T" <br>
  -  #define		OPF_B_250lb			"RHS_HP_FAB250","RHS_HP_FAB250_BD3_UMK2A" <br>
  -  #define		OPF_B_500lb			"RHS_HP_FAB500","RHS_HP_FAB500_BD3_UMK2A" <br>
  -  #define		OPF_B_1000lb		"CE_OPFOR_Bomb_1000lbs_Hardpoint","O_BOMB_PYLON" <br>
  -  #define		OPF_RK_ALL			OPF_RK_DB, OPF_RK_LSR <br>
  -  #define		OPF_RK_DB			"CE_OPFOR_RocketPod_DB_Hardpoint","O_SKYFIRE" <br>
  -  #define		OPF_RK_LSR			"CE_OPFOR_RocketPod_LSR_Hardpoint" <br>
  -  #define		OPF_AA_ALL			OPF_AA_LR, OPF_AA_SR <br>
  -  #define		OPF_AA_LR			"CE_OPFOR_AA_LR_Hardpoint","FIR_OPFOR_AA_HP","FIR_Su25_AA_HP","O_MISSILE_PYLON" <br>
  -  #define		OPF_AA_SR			"CE_OPFOR_AA_SR_Hardpoint","O_R73","O_R77_INT","O_R77","RHS_HP_R60","RHS_HP_R77","RHS_HP_R77M","RHS_HP_R74" <br>
  -  #define		OPF_AGM_ALL			OPF_AGM_LR_ALL, OPF_AGM_SR_ALL <br>
  -  #define		OPF_AGM_LR_ALL		OPF_AGM_LR_GPS, OPF_AGM_LR_HARM, OPF_AGM_LR_IR, OPF_AGM_LR_LSR <br>
  -  #define		OPF_AGM_SR_ALL		OPF_AGM_SR_HARM, OPF_AGM_SR_IR, OPF_AGM_SR_LSR, OPF_AGM_SR_RDR <br>
  -  #define		OPF_AGM_LR_GPS		"CE_OPFOR_AGM_LR_GPS_Hardpoint","RHS_HP_Kh38_INT" <br>
  -  #define		OPF_AGM_LR_HARM		"CE_OPFOR_AGM_LR_HARM_Hardpoint" <br>
  -  #define		OPF_AGM_LR_IR		"CE_OPFOR_AGM_LR_IR_Hardpoint","RHS_HP_KH29" <br>
  -  #define		OPF_AGM_LR_LSR		"CE_OPFOR_AGM_LR_LSR_Hardpoint","RHS_HP_KH25","O_KH25" <br>
  -  #define		OPF_AGM_SR_HARM		"CE_OPFOR_AGM_SR_HARM_Hardpoint" <br>
  -  #define		OPF_AGM_SR_IR		"CE_OPFOR_AGM_SR_IR_Hardpoint" <br>
  -  #define		OPF_AGM_SR_LSR		"CE_OPFOR_AGM_SR_LSR_Hardpoint" <br>
  -  #define		OPF_AGM_SR_RDR		"CE_OPFOR_AGM_SR_RDR_Hardpoint" <br>

#### FIR	
  -  #define		OPF_FIR				"FIR_OPFOR_Combined_HP","FIR_OPFOR_AG_HP","FIR_Su25_AG_HP" <br>
  -  #define		FIR_AA				[#include "\CE_Aviation_Munitions\CE_AvMunitions_Hardpoint_Overhaul\zzLongDefines\FIR_AA.hpp"](CE-AvMunitions_HPD_FIRAA) <br>
  -  #define		FIR_Gen				[#include "\CE_Aviation_Munitions\CE_AvMunitions_Hardpoint_Overhaul\zzLongDefines\FIR_Gen.hpp"](CE-AvMunitions_HPD_FIRG) <br>