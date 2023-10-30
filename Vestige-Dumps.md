This page contains a dump of existing LootTableDatas, LootListDatas, StatusEffectDatas, StatDatas, VestigeSetDatas and EquipmentDatas (as of Early Access Patch 0.3.0) which can be used to modify existing loot tables and or Vestiges. See [this dump](https://pastebin.com/raw/E0Lb59X9) for more detailed stuff (like what each LootList and LootTable contains; based on Early Access Patch 0.2.8). Additionally.

## EquipmentData
A class representing Vestiges. The exact members are probably worth studying. As an example, the following code snippet would change the rarity of Outlawed Works to common and change its Magic Power bonus to 420. [Image](https://cdn.discordapp.com/attachments/1158478093984481410/1159613074588844122/image.png?ex=6531a8d5&is=651f33d5&hm=72ff2d821956f74d4e7f5e9e704adef5563242343c28b127eac22e1dbd13b2c9&)
```
var equipementData = VestigeUtils.getEquipmentDataByDisplayName("Outlawed Works");
equipmentData.statEntries.statEntries.First(s => s.StatData.Name == "Magic Power").entryValue = 420;
equipmentData.rarity = RarityType.Common;
```

Beware that this list also contains Vestiges not used in the game! For a list of all Vestiges that are actually used, see the AllVestigeList LootListData. The dump is formatted in `DisplayName : GUID : UniqueName`. `@` means that the value was null.

```
Chart of Stars : S5Rh376L : Trinket_ForceS2BookSelection_Equip
Kwill Charm : jaDnKRBU : Usable_StarterTeleport_Equip
Incendiary Explosive : j23dQ8fb : Usable_FireGrenade_Uncommon
Kwill : V5CSmqLL : PrologueKwill
Tattered Uniform : tItceSah : C01_StarterArmor
Tattered Armor : MlLVMJVj : C02_StarterArmor
Tattered Armor : aMFs0Rqb : C03_StarterArmor
Weaver Cloak : cEfhALDV : C04_StarterArmor
Weaver Cloak : ISFu6FVT : C05_StarterArmor
Deep Space 9 : RjTfaNEd : C06_StarterArmor
Hair1 : DPc0RRdK : HelmetHair001
Hair2 : 8uWj7m7h : HelmetHair002
Hair3 : CDLTo4sG : HelmetHair003
Hair4 : zPDFNlHA : HelmetHair004
Hair5 : m66Yz6r0 : HelmetHair005
Hair6 : vlslfLbW : HelmetHair006
Hair7 : 0xOrO97D : HelmetHair007
Hair8 : pFSsOAKp : HelmetHair008
Hair9 : s8KKsBAE : HelmetHair009
Hair10 : 3nvCm55E : HelmetHair010
Hair11 : S42NtxRA : HelmetHair011
Hair12 : h0SKMzQg : HelmetHair012
Hair13 : aSBdIMPY : HelmetHair013
Hair14 : C2tfXJPg : HelmetHair014
Hair15 : BjIJby9H : HelmetHair015
Hair16 : npKAA4sn : HelmetHair016
Hair17 : YORSVlta : HelmetHair017
Hair18 : INJyGxw1 : HelmetHair018
Hair19 : 52dLzLf9 : HelmetHair019
Hair20 : yRIBHrsy : HelmetHair020
Hair21 : zu5yEO05 : HelmetHair021
Hair22 : lP0z7MvM : HelmetHair022
Hair23 : RReQ303o : HelmetHair023
Hair24 : KUBGw5ha : HelmetHair024
Hair25 : NyDH3d1o : HelmetHair025
Hair26 : FPXc1xK7 : HelmetHair026
Hair27 : FWult6QA : HelmetHair027
Brain Tuna : xNzBAlc0 : Fish_CostReductionPerTurn
Oozing Jelly : PkRuSD7h : Fish_CritChanceAndPoison
Lucky Horseshoe Crab : IpuovIdO : Fish_DodgeGainCrit
Crimson Kwillfish : OKg3QYHf : Fish_ExtraDamage
Prickly Puffer : fwowJYDo : Fish_HexShatterOnBeingHit
Bluespined Cod : cXV08z1t : Fish_ManaPool
Helmet Crab : 2VpmWcBn : Fish_ShieldPerTurn
Plated Key : wQDeIGWw : BasicKey
Carver's Chisel : byLnfWRQ : Chisel
Fishing Pole : YSKhNXWQ : FishingPole
Jade Key : o3bfjObG : JadeKey
Jade Key : hwyYMjVE : MajesticVaultKey
Gardener's Shears : 6Hbxqn5J : Shears
Health Potion : 7mIWsUwG : SmallHealthPotion
Mercurial Elixir : rPbdWYxS : Potion_Common_Cooldown
Flask of Inspiration : hawAOM2R : Potion_Common_CostReductionRandom
Barrier Potion : tmxzKlFc : Potion_Common_Shield
Elemental Ale : HRyJGapT : Potion_Epic_FrostbiteBurn
Bloodthirst Blend : X6R1qDzl : Potion_Epic_HealOnBeingHit
Heat Seeker Potion : 00KfyWM6 : Potion_Epic_Marked
Tempest Bottle : LrtsESHx : Potion_Epic_Smite
Genie in a Bottle : omH1VOru : Potion_Legendary_Genie
Flask of Serendipity : TMenOoz8 : Potion_Rare_CostReductionAll
Potion of Wisps : JyrF5oPp : Potion_Rare_Evasive
Unstable Brew : IsMo6nl3 : Potion_Rare_PowerIntoDamageReduction
Vengeful Infusion : GEFuNJof : Potion_Rare_ShieldSpikes
Disintegration Oil : MvQbW9uc : Potion_Uncommon_HexShatter
Potion of Power : PQ1m12h2 : Potion_Uncommon_Power
Worn Millstone : SEpQUEvl : VestigeAll_Common_UndroppableDoesNothing_Equip
All Will's Barred : hvqyHSNz : VestigeAll_Rare_GoldOnMana_Equip
Inkbound Renewal : YcSjctIa : VestigeAll_HealOnHitting_Equip
Elemental Materializer : Tkc9bMSM : VestigeAll_Rare_MagicOnKill_Equip
Rolling Stone Charm : dnMDqgSW : VestigeAll_MoreDamageEachAction_Equip
Reactive Pauldrons : NlYYpmmt : VestigeAll_Epic_ReactivePauldrons_Equip
Lazarus' Wheel of Elements : wCnvMAg6 : VestigeAll_WheelofElements_Equip
Pheonix Flames : ex0RK50A : VestigeC01_PheonixFlames_Equip
Laid Rope : UeQK5YSe : VestigeC04_LaidRope_Equip
Living Strands : rtyW6OPK : VestigeC04_LivingStrands_Equip
Squeezing Threads : aTdnUrbu : VestigeC04_SqueezingThreads_Equip
Kinetic Converter : lUyNUVAB : VestigeC05_KineticConversion_Equip
Sacred Sunderer : x3dgsjUm : VestigeAll_Epic_SmiteDamage_Equip
Port-a-Hole : 4zEnNlzf : VestigeAll_Uncommon_Teleport_Equip
Teenage Lapi : AsT9ts8j : Season1_010_Scribe_GremlinIII_Equip
Toddler Lapi : D3lm9qEV : Season1_010_Scribe_GremlinII_Equip
Adult Lapi : tNAyrGGG : Season1_010_Scribe_GremlinIV_Equip
Baby Lapi : 2kVznJgn : Season1_010_Scribe_GremlinI_Equip
Elder Lapi : LDEIk54S : Season1_010_Scribe_GremlinV_Equip
Mossed Spyglass : WkJrUloy : VestigeAll_Common_AddMarked_Equip
Brambled Dolos : seqAsdb5 : VestigeAll_Common_BleedOnBeingHit_Equip
Braced Belt : llrS43JD : VestigeAll_Common_Braced_Equip
Decayed Binding : M9VkHg4L : VestigeAll_Common_BuffThenDebuff_Equip
Burnital Gauntlets : huUveHv8 : VestigeAll_Common_BurnOnBeingHit_Equip
Ink Flat : 66bgIEV9 : VestigeAll_Common_CDOnTurn_Equip
Liar's Dice : VXyVpGsa : VestigeAll_Common_ChanceAP_Equip
Voice of Fortunes : t619rjVI : VestigeAll_Common_ChanceMana_Equip
Elusive Whisper : 53kE8vsM : VestigeAll_Common_Evasive_Equip
Whittling Mitts : oBcPyRaz : VestigeAll_Common_FrostbiteOnTurn_Equip
Future-Willer : mVboesFs : VestigeAll_Common_ManaOnFirstTurn_Equip
Powder Monkey’s Stockpile : frhfHqEX : VestigeAll_Common_PhysicalOnCD_Equip
Training Weights : SqjSovYc : VestigeAll_Common_PhysicalOnCombatEnd_Equip
Stationgrade Klaxon : E0OohPl7 : VestigeAll_Common_PhysicalOnTurn_Equip
Poison Thorn : C6yeNeHM : VestigeAll_Common_Poisonous_Equip
Silenced Metronome : 5D3WTCWm : VestigeAll_Common_QuietMetronome_Equip
Scattered Samples : 0RXbYOtR : VestigeAll_Common_ShatteredWillOnCrit_Equip
Misting Bells : 9GPJNgUr : VestigeAll_Common_ShieldOnOrb_Equip
Rosy Thorn : OXOcUotL : VestigeAll_Common_Spiked_Equip
Stroke of Genius : jMnAMKSS : VestigeAll_Common_StartingMP_Equip
Steady Tortoise : BX8kseKq : VestigeAll_Common_SteadyTortoise_Equip
Verdant Seed : jK0w1eXy : VestigeAll_Common_VerdantSeed_Equip
Inkneedle Compass : rTBXHJKn : VestigeAll_Common_CritChanceDamage_Equip
Outlawed Works : CXaabukG : VestigeAll_Common_MagicDamage_Equip
Kwilling Catcher : VVpNyzfA : VestigeAll_Common_MoreKwillings_Equip
Misery's Whip : 9DQnCCjt : VestigeAll_Uncommon_BleedOnHit_Equip
The Orbulucum : 7Ddxza2l : VestigeAll_Uncommon_BuffOnOrb_Equip
Bead of Flame : QxHyljEK : VestigeAll_Uncommon_BurnOnOrb_Equip
Swift Hare : 3DB3rS58 : VestigeAll_Uncommon_ChanceCD_Equip
Shining Circlet : tDqbhkMf : VestigeAll_Uncommon_CooldownOnOrb_Equip
Boiling Muck : x1cE9jUE : VestigeAll_Uncommon_CritCD_Equip
Twin Fangs : 5Q9DTk9l : VestigeAll_Uncommon_CritChanceBuild_Equip
Braided Acacia : 1daxEdaH : VestigeAll_Uncommon_DamageOnBeingHit_Equip
Shadow Shroud : B3J9S8tF : VestigeAll_Uncommon_DamageOnDodge_Equip
Unstable Effigy : fQwjjKck : VestigeAll_Uncommon_DamageOnOrb_Equip
Unstable Circuitry : 4RBoqBIP : VestigeAll_Uncommon_DamageOnShield_Equip
Tracker’s Cleats : 4Kz9jeRa : VestigeAll_Uncommon_DodgeOnMove_Equip
Flamey-o : XkyrbLOy : VestigeAll_Uncommon_Flameo_Equip
Gossamer Dream : Nb2bywzr : VestigeAll_Uncommon_FragileMP_Equip
Frozen Finger : QcB3NNC8 : VestigeAll_Uncommon_FrostbiteAll_Equip
Frozen Heart : V8TddWa7 : VestigeAll_Uncommon_FrostbiteOnBeingHit_Equip
Bead of Ice : p4KFem6b : VestigeAll_Uncommon_FrostbiteOnOrb_Equip
Golden Egg : L2P8RJlq : VestigeAll_Uncommon_GoldOnBeingHit_Equip
Cheesecards : TgrokX77 : VestigeAll_Uncommon_GoldOnCrit_Equip
Whispered Invitation : SVa28qsr : VestigeAll_Uncommon_HealOnDodge_Equip
Tiny Heartstone : Xb6UrNRk : VestigeAll_Uncommon_HealOnTurn_Equip
Coin of Shadow : omCvgYY7 : VestigeAll_Uncommon_KwillingOnCombat_Equip
Tarnished Treasure : 9YPlgRO0 : VestigeAll_Uncommon_MagicalOnCD_Equip
Harmonizing Whistle : y0TI07gw : VestigeAll_Uncommon_MagicAndPhysical_Equip
Parsimonious Power Source : BABQB0cN : VestigeAll_Uncommon_ManaIfZeroPower_Equip
Shadowbook : dfRnQmyI : VestigeAll_Uncommon_ManaOnCombatStart_Equip
Seatrickle : TAMyVN7z : VestigeAll_Uncommon_ManaOnEnemyDeath_Equip
Herald's Sandals : lsNP17jJ : VestigeAll_Uncommon_MoveCDs_Equip
Deceitful Runes : wX2QCSto : VestigeAll_Uncommon_OnHitHex_Equip
Shattered Crown : 9R0bWyYk : VestigeAll_Uncommon_OnHitShatter_Equip
Vowmark : pl89Gtok : VestigeAll_Uncommon_PhysicalOnHealthMax_Equip
Survivor Bonsai : r78dXLbJ : VestigeAll_Uncommon_PhysicalOnHPLost_Equip
Softened Wispit : TDA9pImy : VestigeAll_Uncommon_PhysicalOnTurn_Equip
Traitor's Dagger : hKyB19Bc : VestigeAll_Uncommon_PoisonOnCrit_Equip
Bead of Ivy : ygv9SdRw : VestigeAll_Uncommon_PoisonOnOrb_Equip
Alchemist's Toolbelt : 78aKQQTA : VestigeAll_Uncommon_PotionOnEnd_Equip
Counterassistance : KM9ugFCf : VestigeAll_Uncommon_PreciseOnDodge_Equip
Stonemind : BDwRRqJH : VestigeAll_Uncommon_RecursiveRing_Equip
The Lion's Share : fvbPYbSv : VestigeAll_Uncommon_ShatteredWillOnDeath_Equip
Fleece of Gold : ucjNpejP : VestigeAll_Uncommon_ShieldBonusOnShield_Equip
Pulsar Belt : VCmxOAsR : VestigeAll_Uncommon_ShieldDamage_Equip
Steel-brella : bfo0rRlR : VestigeAll_Uncommon_ShieldPhysical_Equip
Mossmother’s Embrace : e2RAXQR5 : VestigeAll_Uncommon_Slippery_Equip
Cloak of the Conspirator : DcadYWkD : VestigeAll_Uncommon_SneakAttack_Equip
Bead of Metal : UBx00YY4 : VestigeAll_Uncommon_SpikedOnOrb_Equip
Barbed Bones : WnDmM05p : VestigeAll_Uncommon_SpikedOnStart_Equip
Rotting Calzone : SgjKTsSr : VestigeAll_Uncommon_StunOnOrb_Equip
Uelima's Whetstone : jNpucWmJ : VestigeAll_Uncommon_UelimasWhetstone_Equip
Verdant Sprout : JfPkgGPX : VestigeAll_Uncommon_VerdantSprout_Equip
Worm Trophy : apyJX7Xf : VestigeC01_Uncommon_HeatStarter_Equip
Shuriken Pouch : j906WCeU : VestigeC02_Uncommon_ShurikenPouch_Equip
Scrying Table : txuYcNeK : VestigeC03_Uncommon_PsionicCharge_Equip
Laid Rope : ONl074Bk : VestigeC04_Uncommon_ThreadShield_Equip
Ruhnstone Sled : rtRBQNQH : VestigeC05_Uncommon_MomentumPerTurn_Equip
DARVe Replicator : AXCN4RRW : VestigeC07_Uncommon_DronePerTurn_Equip
Cracked Shackles : A4akqFjw : VestigeC08_Uncommon_PassiveBonusOmniDamage_Equip
Victor’s Chits : HO3SJfc8 : VestigeC09_Uncommon_PassiveBonusCritDamage_Equip
Burden of Wisdom : 4SvApnPY : VestigeAll_Uncommon_CostlyMana_Equip
Kwill Charm : Se5GTa3M : VestigeAll_Uncommon_HeartCharm_Equip
Token of Regret : Ir1sal6T : VestigeAll_Uncommon_TokenOfRegret_Equip
Spear of the Gods : gdT5NT8E : VestigeAll_Uncommon_WalkingBoots_Equip
Scorched Request : gOGu3o9j : VestigeAll_Rare_APFirstCast_Equip
Pocketwatch of Alacrity : g02Sh8u2 : VestigeAll_Rare_APOnCombatEnd_Equip
Chalice of Champions : XQWPesCP : VestigeAll_Rare_APOnConsume_Equip
Golden Sails : B1l0d27L : VestigeAll_Rare_APOnMaxHealth_Equip
Pressurization Tank : SgK5IfoP : VestigeAll_Rare_BuffOnHealth_Equip
Frostfire Ember : 3VbwmRGg : VestigeAll_Rare_BurnOnFrostbite_Equip
Acknowledgement of Exemption : MuwalM72 : VestigeAll_Rare_CDFirstTurn_Equip
Blooming Uhn : gnnCXSKR : VestigeAll_Rare_ChanceDamage_Equip
Study of Windsong : lc7lF8h4 : VestigeAll_Rare_ChanceMarked_Equip
Shocking Corecap : ShhNHcmS : VestigeAll_Rare_CritToStun_Equip
Fryjda's Mistake : 2cWS93q4 : VestigeAll_Rare_DamageOrb_Equip
Thantalope's Tuft : RJCIRAVO : VestigeAll_Rare_DiscountsOnDodge_Equip
Primeval Clay : noTts66p : VestigeAll_Rare_DoubleFirstTurn_Equip
Ermong's Egg : f8Hpoo1Y : VestigeAll_Rare_ErmongsEgg_Equip
Bottled Whirlwind : zoXEduhs : VestigeAll_Rare_EvasiveOnTurn_Equip
Burning Heart : r9rIQFxu : VestigeAll_Rare_FireHeart_Equip
Flaming Fist : 4jjlMb7m : VestigeAll_Rare_FireOnHit_Equip
Frosted Halfcharm : 4lrGsBQz : VestigeAll_Rare_FirstHitFrostbite_Equip
Stoneblossom : 3txqYKuy : VestigeAll_Rare_GarnetKeystone_Equip
Glass Cannon : JNgK4pYA : VestigeAll_Rare_GlassCannon_Equip
Nydas' Golden Touch : SkBvSdrP : VestigeAll_Rare_GoldOnConsume_Equip
Box of Truffles : HBFq92RR : VestigeAll_Rare_GoldOnEnemyDeath_Equip
Pendant of the Weaver : fvlR1uje : VestigeAll_Rare_GrenalasPendant_Equip
Faulty Flask : flTIaRCU : VestigeAll_Rare_HealOnBeingHit_Equip
Teeth on a String : 58HDdBo5 : VestigeAll_Rare_HealOnEnemyDeath_Equip
Health Stimulant : jjazl9yh : VestigeAll_Rare_HealOnHit_Equip
Scalding Halfcharm : kMzqX3Rh : VestigeAll_Rare_InspirationOfFlame_Equip
Heavenly Eclipse : REFGlRMH : VestigeAll_Rare_MagicAndPhysical_Equip
All Will's Barred : el8Hah8n : VestigeAll_Rare_ManaOnCrit_Equip
Ringleader’s Hat : t3tp8Hwp : VestigeAll_Rare_ManaOnShieldDeplete_Equip
Death's Scythe : Q580J5CJ : VestigeAll_Rare_MaxHPOnKill_Equip
Mobius Vine : 97U53Wxh : VestigeAll_Rare_MaxHPPerCombat_Equip
Amulet of Floral Transposition : wwSAg7ST : VestigeAll_Rare_OnDodgeBoost_Equip
Uhnic Charge : dylt8F7L : VestigeAll_Rare_OrbBuff_Equip
Bounty Hunter's Pistol : SvJLVvkS : VestigeAll_Rare_Overkill_Equip
Harbinger's Trophy : exeRJkCW : VestigeAll_Rare_PhysicalOnOverkill_Equip
Poisoned Heart : OsY208lj : VestigeAll_Rare_PoisonHeart_Equip
Inkley Map : 7xo0HIKl : VestigeAll_Rare_PowerPerMana_Equip
Stone Pitchpipe : 1NQDSNgG : VestigeAll_Rare_RandomAbilityDiscount_Equip
Cultivated Harmonies : aNfQFBhq : VestigeAll_Rare_AllAbilityDiscount_Equip
Counselor's Ledger : nrgDkWD9 : VestigeAll_Rare_ReductionOnUse_Equip
Withered Tracks : OWmfpWRe : VestigeAll_Rare_RootImmune_Equip
Defense Matrix : V97DggGp : VestigeAll_Rare_ShieldOnHealthHalf_Equip
Hammer of the Broken Rail : 3cz753Io : VestigeAll_Rare_ShieldOnHit_Equip
Thunderstruck Bell : D6ghQPkJ : VestigeAll_Rare_ShockedOnTurnStart_Equip
Malfunctioning Multitool : 1gTrQWXH : VestigeAll_Rare_SmiteOnCrit_Equip
Swindler's Getaway : e1bw44d5 : VestigeAll_Rare_SpikedPerDodge_Equip
Frozen Statue : vJ9ux19N : VestigeAll_Rare_StunOnFrostbite_Equip
KG's Cage : 7c9xjwst : VestigeAll_Rare_StunRandom_Equip
Unearthed Relic : vkYpgRcr : VestigeAll_Rare_UnearthedRelic_Equip
Verdant Blossom : drJ3Xnn8 : VestigeAll_Rare_VerdantSeedling_Equip
Wit’s Bloodboiler : KA8Xf44M : VestigeAll_Rare_VigorOnBleed_Equip
Miner's Gloves : CBfJ7PKS : VestigeC01_Rare_MinerGloves_Equip
Retractokin : atTv1SyQ : VestigeC02_Rare_LeftoverShuriken_Equip
Chilling Presence : qlhOrf0D : VestigeC03_Rare_FrostAura_Equip
Faded Mandala : 0vInzhp0 : VestigeC04_PassiveWeaving_Equip
Stonecutter’s Tools : W1QdpOKK : VestigeC05_Rare_MomentumStart_Equip
Quandary Machine : zYaKkHRb : VestigeC07_Rare_IncreaseDroneDamage_Equip
Freedom Tally : 80wdMQTa : VestigeC08_Rare_GainPassiveBuilderOnTurnStart_Equip
Godscourt Crown : SNQsWedy : VestigeC09_Rare_GainPassiveOnTurnStart_Equip
Dun’s Head : OyUqKHmK : VestigeAll_Rare_Crit_Equip
Crystalarium : wt0GREff : VestigeAll_Rare_Crystalarium_Equip
The Sovereign’s Flag : NYkKBKou : VestigeAll_Rare_StunnedDamage_Equip
Marbled Cuffs : l5hXyFs7 : VestigeAll_Rare_WeightOfStone_Equip
Tea for Two : HEsPzGnn : VestigeAll_Epic_AllyHeal_Equip
Blessed Brickstones : 6z5mtEhm : VestigeAll_Epic_APPerTurn_Equip
Brand of the Frostshade : GqkEXKvH : VestigeAll_Epic_BurnDamageOnBurn_Equip
Paradigm Shift : 8BE1xwNx : VestigeAll_Epic_CDPerBinding_Equip
Inkritto : 37gBGQ0p : VestigeAll_Epic_CritCD_Equip
Dice of Fates : yyxTLlM3 : VestigeAll_Epic_D20_Equip
Pile of Tiles : yEjEf8zM : VestigeAll_Epic_DamageRandom_Equip
The Uhnstave : ISud9xnx : VestigeAll_Epic_DamageReduction_Equip
Tongue of the Frozen Flame : nGS7C5AR : VestigeAll_Epic_FrostbiteOnBurn_Equip
Special-Issue Stabilizer : ITN1W6SC : VestigeAll_Epic_FrostbiteProc_Equip
Crafted Siphons : L2IE6AHp : VestigeAll_Epic_APOnEnemyDefeat_Equip
Controlled Explosives : kMS9CGsV : VestigeAll_Epic_ImpactExplosives_Equip
Karnivol Kandy : LbNKAION : VestigeAll_Epic_KarnivolKandy_Equip
Miser's Purse : IWOyBK5x : VestigeAll_Epic_MisersPurse_Equip
Archaic Innards s : XMCFhB2D : VestigeAll_Epic_MoveOnFirstTurn_Equip
Roots of Reprieve : a0PEFegF : VestigeAll_Epic_OnKillReducePhysicalCosts_Equip
Leaky Pen : LjD5DAqf : VestigeAll_Epic_OrbSpawn_Equip
Bone Calcifier : RgegKPK8 : VestigeAll_Epic_PhysicalOnBeingHit_Equip
Shaheen's Shimmering Shadow : KLJlEsFC : VestigeAll_Epic_ShaheenShadow_Equip
Malformed Tracing : PXsXG31K : VestigeAll_Epic_ShatteredWillOnCast_Equip
The Tempest's Wrath : xwpvTWxH : VestigeAll_Epic_SmiteAll_Equip
Armored Porcupine : Djv18J0x : VestigeAll_Epic_SpikedOnShield_Equip
Magma Metal : 7zM6ePvY : VestigeC01_Epic_BurnHeat_Equip
The Tracker’s Contract : tDsca3Em : VestigeC02_Epic_ShurikenPouch_Equip
Seer's Premonition : wkTdmr6R : VestigeC03_Epic_MarkingAura_Equip
Strings of Fate : zREuqMVR : VestigeC04_Epic_ThreadDamage_Equip
The Last Pillar : K5DWlEWC : VestigeC05_Epic_APPerMomentum_Equip
Captain’s Ciphers : EKN3dBet : VestigeC07_Epic_BuffMissionLeader_Equip
Dun's Remains : zfWECHFS : VestigeC08_Epic_PowerOnComboUse_Equip
Boon of a Patron : fV2cLx90 : VestigeC09_Epic_BonusSmiteDamage_Equip
Heart of the Last Lifeless : JWoyM2oq : VestigeAll_Legendary_APOnMaxHP_Equip
Conduit of Hybridized Ages : JI8baRwf : VestigeAll_Legendary_APOrb_Equip
Mumzy's Money Machine : rr1osA4u : VestigeAll_Legendary_APPerGold_Equip
Wolo's Bloodletter : uDsTNvn1 : VestigeAll_Legendary_Bloodletter_Equip
Disassembly Prototype #12 : CybW1AR3 : VestigeAll_Legendary_CombinatoricGate_Equip
Vulkus' Bond Enhancer : JUkmHlrz : VestigeAll_Legendary_ConserveWill_Equip
Aspect of Ash-Alun : cSOQAHWJ : VestigeAll_Legendary_CriticalAspect_Equip
Baelor's Tongue : gAGhAQPO : VestigeAll_Legendary_DamageOnCrit_Equip
Refractory : CXFFhtuI : VestigeAll_Legendary_DamageOnHit_Equip
The Trickster's Hook : PaGYS89o : VestigeAll_Legendary_Dodge_Equip
Contrition of Allyra : SSRpGcKb : VestigeAll_Legendary_DoubleShield_Equip
Needle of Endless Duplication : j9An7ba3 : VestigeAll_Legendary_DoubleSpiked_Equip
Infernal Cascade : BRdwTp28 : VestigeAll_Legendary_Infernal_Equip
Sparking Battery Coil : k8VbcIas : VestigeAll_Legendary_ManaOnAction_Equip
Ink Tap : GeMFuoBy : VestigeAll_Legendary_ManaSapper_Equip
Nim's Oath : DBJk1U7y : VestigeAll_Legendary_NimsOath_Equip
Ohmic Orb Walkers : IErCsrr3 : VestigeAll_Legendary_OhmicOrbWalkers_Equip
Window to Eternal Longing : wPKslpHa : VestigeAll_Legendary_PhysicalOnHeal_Equip
Byron The Talking Book : Xj8ShuSl : VestigeAll_Legendary_PosessedItem_Equip
Predator's Quintessence : Y18B75ww : VestigeAll_Legendary_PredatorsQuintessence_Equip
Gavel of the Dam : jthsGHgM : VestigeAll_Legendary_ShatteredWillOnHit_Equip
Prime Essentium : m36s619B : VestigeAll_Legendary_ShieldOnDamage_Equip
The Zephyrion : 5bE8tuID : VestigeAll_Legendary_ShockedOnHit_Equip
Forged Lightning Bolts : tPuR9vJT : VestigeAll_Legendary_SmiteAgain_Equip
Taetra Twin : tFl8jkpD : VestigeAll_Legendary_TaetraTwin_Equip
The Clepsydranium : aLoEMtQu : VestigeAll_Legendary_TheClepsydranium_Equip
The Mirrorspire Pact : fBWwTTov : VestigeAll_Legendary_WhisperedPact_Equip
The Fountain of Creation : lKqBgTL1 : VestigeAll_Legendary_WillOnCD_Equip
Sybil the Lava Lizard : S8tT2G8e : VestigeC01_Legendary_HeatMax_Equip
The Emerald Leaf : N6zGAylf : VestigeC02_Legendary_Stealth_Equip
The Seer Shards : fWVsDXXG : VestigeC03_Legendary_APPerAura_Equip
Loom of the Lost Artisan : NugXS8Gm : VestigeC04_WebOfControl_Equip
The Stonesteel Boulder : uvCNMQBd : VestigeC05_TemperedMetal_Equip
The Allysian Glaciator : GAXn5WEG : VestigeC07_Legendary_DamageOnFrostbiteDroneHit_Equip
The Godscourt Seal : SnRwxV4x : VestigeC08_Legendary_ExtraCombo_Equip
Yoren Keyspear : 97k9XLlM : VestigeC09_Legendary_VelocityOnDeath_Equip
Wit’s Book of Magic : rTeM1l8v : VestigeAll_Legendary_DraftedCD_Equip
```

## LootListData
This is a List of Pairs of EquipmentData and an int which decides the weight/change of said Equipment in that list. Adding/Removing a pair (called LootTicket) will let Equipment appear/disappear from selections, drafts, ... . Change the integer will change the chance at which certain Equipment Appears.

```
Event_Keymaker_KeyPile_LootList : IflG2bLd
Curios_LootList : rY7SbAPt
Treasurepot_GainRunCurrency_LootList : LN6xEULX
SycophantVestigeList : XtxOcsTt
TravelerVestigeList : EejIeuoN
TrollVestigeList : y3FHx1PC
ItemDraft_SentientInkling_LootList : RP8YBtRE
Pilfer_All_Vestige_LootList : dA8sk7tj
Pilfer_Consumable_LootList : 3KzkdbeX
Pilfer_LootList : FV6NMNjS
Pilfer_LootList_NotGuaranteed : 2vUbuNHB
Pilfer_WorldItems_LootList : oIwl50Mx
GoldCurrency1 : ponI9V8s
GoldCurrency2 : 9KjvyQyw
GoldCurrency3 : whJlDyKf
GoldCurrency4 : ah73zN0E
GoldCurrency_NotGuaranteed : 6XkvWA0F
HealingItemBasic : Q8RlAoKU
RunCurrencyBasic : r6VYw6rW
RunCurrencyHighValue : 4Y4wCXDW
RunCurrencyOnly1X : ELm2UXD4
RunCurrencyOnly2X : qUOsWOII
RunCurrencyOnly4X : R08jbqL6
RunCurrency_HighNotGuaranteed : PItF1NLF
RunCurrency_NotGuaranteed : NzJmWwwX
DestructibleBasic : Rr8DmkgV
DestructibleBasicNotGuaranteed : SFDauUBL
DestructibleExtraHealingLowUnrankedOnly : r68IA4mt
AllClassVestigeList : LGBrNDJu
AllEquipmentList : SATx0CNY
AllVestigeList : QAgrXo76
AllVestigeList_ClassVestigeHighWeight : H8uYIwdr
CommonAccessoryList : bTWu3Eqy
EpicAccessoryList : eaTq0mzN
LegendaryAccessoryList : HwxCGBrx
RareAccessoryList : A0DKVmzn
StarterArmorList : nV5BnvoG
StarterKwillList : Rqyj7p3b
StarterWeaponList : AKSmx9sd
UncommonAccessoryList : tbhhcTuI
AllFishList : BhXuVmxK
AllKeyList : rxpyO1SQ
BasicKeyOnly : B2141kRw
DestructibleSharedList : wLvWpwCw
FishingHoleList : rfwAtzFO
MemoryBlueprintsList : CBJot4tn
Potion_Epic+_List : rL0vh9FY
Potion_List : l88Maw6r
Potion_Rare+_List : Hr30EtTE
Potion_Starter_List : P0M6crP2
TaskQuillList : 0DbBquGN
TaskQuillList_HighChance : oJEFrAh9
TaskQuillList_LowChance : FnsYmHRg
TaskQuillList_MediumChance : CBSaGxQb
WorldItemList : O0OTMWII
WorldItemLowChanceList : o0o0l9kB
BonkUpgrade_Legendary_Mine_LootList : RBJLPBqg
BonkUpgrade_Legendary_Mine_LootList_NotGuaranteed : vp7gl6WL
LeapingStrike_Legendary_Excavate_LootList : qUB5Ylnw
LeapingStrike_Legendary_Excavate_LootList_NotGuaranteed : E5HdLHqU
Season1_010_Scribe_GremlinIII_LootList : UPrbG18d
Season1_010_Scribe_GremlinII_LootList : hPNetcvt
Season1_010_Scribe_GremlinIV_LootList : eeqrOkT0
Season1_010_Scribe_GremlinI_LootList : pImXb9r3
Season1_010_Scribe_GremlinV_LootList : pUYS0agn
```

## LootTableData
These contain different things, but the interesting one is that each contains random LootLists which provide a random drop item each. They might also Filter each LootListData by a certain rarity.

```
SeaBreach_Interactable_LootTable : Mm1MmAgm
Event_BloodMerchant_Totem_Legendary_LootTable : rGE9D7OF
Event_BloodMerchant_Totem_Rare_LootTable : A6HESHqO
Event_BloodMerchant_Totem_RunGold_LootTable : BGsRkVua
Event_DarkKwill_Curse_LootTable : mDPw9nXG
Event_DelayedGratification_LegendaryFontCountdown_LootTable : 1kPxEMfj
Event_DelayedGratification_RareFontCountdown_LootTable : QWo4QQm0
Event_Gambling_LootTable : kW2HubCT
Event_Handcrafted_GetEpic_LootTable : shWFAnbp
Event_Handcrafted_GetRare_LootTable : BPPTHV8p
Event_Handcrafted_GetUncommon_LootTable : FhFHYmlH
Event_Keymaker_KeyPile_LootTable : nLSAzJkd
Event_Keymaker_RandomKey_LootTable : melmk1dP
Event_Keymaker_RandomPotion_LootTable : khg9FcWw
Event_LoanShark_GainLargeKwillingsAndDebuff_LootTable : bnht4r1A
Event_LoanShark_GainSmallKwillings_LootTable : 3QkT99N5
Event_LoanShark_PayKwillingsGainBuff_LootTable : 42DjAwNr
Event_Lucky_BigRewardNoLuck_LootTable : cnRwmDOn
Event_Lucky_MidRewardLowLuck_LootTable : 5PAMQusN
Event_RandomReroll_GetReroll_LootTable : zn3hIwrv
InventoryModification_Interactable_LootTable : ugf0DWML
Curios_Vestige_LootTable : tVUN4O3O
Mutator_DraftsAreRandomDrops_CommonDropTable : b6S3rDKx
Mutator_DraftsAreRandomDrops_EpicDropTable : VFJ5OsLO
Mutator_DraftsAreRandomDrops_LegendaryDropTable : tzRVFIXf
Mutator_DraftsAreRandomDrops_RareDropTable : 4Y9GRJgV
Mutator_DraftsAreRandomDrops_UncommonDropTable : g1wetXsV
Treasurepot_GainRunCurrency_Death_T1_LootTable : L4A7Nqfm
Treasurepot_GainRunCurrency_Death_T2_LootTable : dLxbaNBo
Treasurepot_GainRunCurrency_Increment_T1_LootTable : 8DDTFzry
Treasurepot_GainRunCurrency_Increment_T2_LootTable : OOBJEotv
AbilityUpgradeDraft_Interactable_LootTable : l4JWTb1O
Heal_Interactable_LootTable : o2RAT7C2
MemoryDraft_Interactable_LootTable : T6NLLBup
Pilfer_All_Vestige_LootTable : WTgxKXGy
Pilfer_Base_LootTable : Dv42zHNL
Pilfer_Consumable_LootTable : HW1qT7gU
Pilfer_Medium_LootTable : dA9t4bvJ
Pilfer_Vestige_Epic_LootTable : PAOIuc7c
Pilfer_Vestige_Legendary_LootTable : b7ypqm7p
Pilfer_Vestige_Rare_LootTable : JTEGuq3g
Pilfer_Vestige_Uncommon_LootTable : nW9K7zxX
BaseQuestPackLootTableData : WO9H8Yod
Counselor_001_QuestPack_LootTableData : JheGH9oH
Spooler_001_QuestPack_LootTableData : x5YLqOCr
Stigmatist_001_QuestPack_LootTableData : shHO36Q8
Tinkerer_001_QuestPack_LootTableData : lJIOKcgu
OneGlyph_LootTable : 5dKgVCqY
SmallAmountRunCurrency_LootTable : baacmbsB
VerySmallAmountRunCurrency_LootTable : 9DRIxGnx
VerySmallAmountRunCurrency_VeryLowGlyphChance_LootTable : rbxp9rrU
FadingStoryRewardTable : rkscuuaK
Glyph_T1_RewardTable : QFDQAKD8
Glyph_T2_RewardTable : gYqkOP9U
GoldCurrencyRewardTable : Rhd2eARK
InkwellRewardTable : 0lsdWjIx
KwillingCage_T1_Big_RewardTable : E3NI6ULk
KwillingCage_T1_RewardTable : vwdIqpep
KwillingCage_T2_Big_RewardTable : hUP13FT0
KwillingCage_T2_RewardTable : yFxAJcx3
BasicDestructible_Personal_LootTable : IkWWgO4U
BasicDestructible_Shared_LootTable : EprncCPg
HealingItemRewardTable : V6TGqbWk
MemoryBlueprintItemRewardTable : lQqpUkkR
MiniBoss_EncounterRewardTable : 7kGz3K7V
Villain_Kraken_EncounterRewardTable : 3nQh9CqK
Villain_Raven_EncounterRewardTable : TbL8qvfP
Villain_Shadow_EncounterRewardTable : IFVMYAuQ
BloodMerchantRewardTable : nOum4sqc
KwillingField_RunCurrencyRewardTable : ebXbXenY
BloodMerchantLootTableData : gzhX6k0I
Chest_Prologue_Intro : 6cgeqj1Q
Prologue_Kwill : Dy87edvq
DEPRECATED_RunQuestRewardsS2 : Ot1KFkhV
DEPRECATED_RunQuestRewardsS3 : ufgPLSkO
RunQuestRewards_LootTable : jYPODDOW
FishingHole : mTWjkBsh
FishingHole_Seawell2 : Cwp2Q1b7
Atheneum3__Group1_LootTable : 5RYdrP3s
Atheneum2__Group_Ink1_LootTable : DKSHNb9r
WorldFragments2__Group_Ink1_LootTable : aEbrNAYR
WorldFragments2__Group_Ink2_LootTable : TyzVFyeS
TreasureChest_Segmentboss : QpJATlsJ
DefeatMiniboss_LootTable : 44c0SWEU
InkOrb_Boss : n0RNXEJS
InkOrb_KeyOnly : 4hVWXXSp
InkOrb_Segment2Boss : 5PEgzga5
InkOrb_Small : jkOSCnCp
PotionsConsumables : y3Wq2qLq
PotionsConsumables_Starter : bUeSJDdj
BossTreasureChest_Stage0 : E2YgUgvn
TreasureChest_Starter : 1N1uc1aB
ProvingGrounds_EquipmentVendor_Accessory_Epic : cDzK1Fhs
ProvingGrounds_EquipmentVendor_Accessory_Legendary : OTHLyygr
ProvingGrounds_EquipmentVendor_Accessory_Rare : LORCGbv4
ProvingGrounds_EquipmentVendor_Accessory_Uncommon : zLCO5srQ
ProvingGrounds_EquipmentVendor_Conduit_Epic : jODaMP5l
ProvingGrounds_EquipmentVendor_Conduit_Legendary : se1XXg7n
ProvingGrounds_EquipmentVendor_Conduit_Rare : GoEu9AbB
ProvingGrounds_EquipmentVendor_Inspiration_Epic : ftCwuLN1
ProvingGrounds_EquipmentVendor_Inspiration_Legendary : flQ9T41D
ProvingGrounds_EquipmentVendor_Inspiration_Rare : BwmAJBMr
ProvingGrounds_EquipmentVendor_Usable_Epic : Bqsymk7A
ProvingGrounds_EquipmentVendor_Usable_Legendary : ngd1unSQ
ProvingGrounds_EquipmentVendor_Usable_Rare : u6Dft14O
ProvingGrounds_EquipmentVendor_Weapon_Epic : nrY4norC
ProvingGrounds_EquipmentVendor_Weapon_Legendary : G619fcoX
ProvingGrounds_EquipmentVendor_Weapon_Rare : Cla7WsmV
C05_OB_Inscription_LootTableData : 4dJYcW1H
S2_Captive__100_Appendage_LootTableData : 7NI5eb77
S2_Captive__200_Appendage_LootTableData : 880e9PyF
S2_Captive__300_Appendage_LootTableData : 71nIN5Gd
S2_Explore__300_Leg_LootTableData : MgyCPvGR
Season1_010_Scribe_OpalSlab_LootTable : Q2OEBdjT
BonkUpgrade_Legendary_Mine_LootTable : hLqn3Woq
LeapingStrike_Legendary_Excavate_LootTable : 3SxBrUJP
SmashUpgrade_Legendary_Demolish_LootTable : 4IUnc4Og
C07_SC_Aspect_LootTableData : 46m0SLXa
C07_SC_Key_LootTableData : DCupbfgX
C08_Yorebreaker_Aspect_LootTableData : YOckhoPP
C09_Godkeeper_Aspect_LootTableData : vqn0dP33
Season1_010_Scribe_LootTableData : 5hL189KP
Season1_Index_010_Intro_Index_LootTable : GW94CRAL
Season1_Index_210_Darvie_QuestItem_LootTable : eLWcEUBY
Season1_Index_220_Mimic_QuestItem_LootTable : dB13GkYw
Season1_Index_230_Kora_QuestItem_LootTable : Wm7sMWsY
Season1_Index_300_Opal_Book_LootTable : RmcGmg7a
Gardener_030_Shears_RewardLootTable : 3KzMWVjV
VestigeAll_Uncommon_KwillingOnCombat_KwillingDrop_LootTable : nMjG63w1
VestigeAll_Rare_GoldOnConsume_LootTable : h9F46aAK
```

## StatDatas

```
 : o4YdspXs : AdditionalMagicFind
 : xMWwbofn : AmuletPower
 : kM2hCD2d : AreaEffect
 : 0bUJd4y4 : AuraCount
 : X5A81guj : BindingLevel
 : DOSGf8SO : BlightAttack
 : mSxOm8b3 : Block
 : kXTcKnyV : ChallengeRating
 : 7Rxmhgq3 : ChanceSpawnOrbOnEnemyKilled
 : n8jxF9rp : ChanceSpawnOrbOnEnemyTriggerPoint
Omni Damage : kpnF2coo : Core_AbilityPower
Orb Chance : QhnQypQJ : Core_ChanceSpawnOrbOnEnemyHit
Orc Cooldown Reduction : uxBzpHRx : Core_CooldownPerOrbPickup
Crit Damage : 3FXVvW6T : Core_CriticalDamageMultiplier
Crit Chance : J6UByQa8 : Core_CriticalHitChance
Damage Resist : 3TCx0XPg : Core_DamageReduction
Magic Damage : K3G3pgjn : Core_MagicPower
Will Reserve : bFwnYuVx : Core_ManaPointsMax
Will Per Orb : S6n8nHlc : Core_ManaPointsPerOrbPickup
Max HP : VOj3zfre : Core_MaxHp
Movement Per Turn : h9srdbWs : Core_Movement
Physical Damage : zO4KuGPK : Core_PhysicalPower
Shielding : EevgwYu5 : Core_ShieldPerTurn
Damage Resist : pq6hlsOe : Core_UncappedDamageReduction
CritTriggersFullCooldownToggle : Dp4MeXPR : CritTriggersFullCooldownToggle
 : A3xbQ1as : CurrentEnergyShield
 : nJj1wHLS : CurrentHp
 : qgVhjeco : CurrentHpBeforeLastDamage
 : kvrYgaKv : CurrentMovementAmount
 : pvw9uUnH : DamageMultiplier
 : 11Ow8QNv : DamageMultiplier_UsableTag
 : rgR8V75u : DamageMultiplier_WeaponTag
 : VTWrO4SH : DamageOverTime
Damage Resist Max Override : nEzGDgtv : DamageReduction_MaxOverride
 : RSxY7Y51 : Defense
Dodge Chance : zpO7e347 : DEPRECATED_DodgePercent
 : 4wqezICX : DEPRECATED_IncomingDamageReduced
 : m9SkooKD : DespawnedHp
Dodge Chance : e9vCI1hn : DodgeActivated
 : l0WNQEem : DoT_Bleed_DamageTo_Stat
Bleed Damage : GQJcb8UF : DoT_Bleed_Damage_Stat
 : r8LvUe1A : DoT_Burn_DamageTo_Stat
Burn Damage : vBPDze3C : DoT_Burn_Damage_Stat
 : hfVI0nDK : DoT_Frostbite_DamageTo_Stat
Frostbite Damage : GxdpGRgP : DoT_Frostbite_Damage_Stat
 : KjYwvPOy : DoT_Poison_DamageTo_Stat
Poison Damage : WUdvpDOO : DoT_Poison_Damage_Stat
Spiked Damage : 3tlEcxSf : DoT_Spiked_Damage_Stat
 : O89REMhX : EnemyAbilityUseCount
 : SF1ScOK9 : EnemyAttack
 : 713brG5P : EnemyWinValue
 : AQUQofPh : ExtraLives
 : TWM45OpA : FlatDamageReduction
 : sbanPBRh : GoldMultiplier
 : drpRgo6E : GroundGunkLastAttackOpportunityId
 : 1SDlVYuI : HealDecreasePercent
 : pROS9yE0 : HealIncreasePercent
 : DHgxDS5m : HealOnHit
 : vgYa6ah8 : HealthPodHealValue
 : otI6g84A : HpRegenPostCombat
 : ezcudSpQ : IncomingCriticalHitChance
 : FtBty9sm : IncomingDamageMultiplier
 : IkvTI2Oq : IsBoss
 : v1BI5AAy : IsUnmovable
 : 8WFFkqUP : IsVillain
 : 2nWCUf5B : ItemLevel
 : ggntvzpF : Level
 : HNbnAABg : ManaPointsGainOnBeingHit
 : APX0UD7I : ManaPointsGainOnHit
 : tVkbaSLL : ManaPointsRegenPerTurn
 : ogsnL3Pq : MaxHpMultiplier
 : UDoEpC6j : MinHpPercent
 : frNtAO1z : NearDeathHpThreshold
 : sqThf2PJ : NumFailedRuns
 : 9QpTgVjt : NumSuccessfulRuns
 : 0QnywPkl : OutgoingDamageReductionMultiplier
 : ewyMKwUQ : RankedDifficultyLevel
 : YhryT6Wf : RankedDifficultyLevel_MP
 : gQKLeQ3n : RankedDifficultyLevel_SP
 : SgbJbG2n : RegenOnPlayerStartOfTurn
 : ddo60Xb9 : RerollKwillingCostMultiplier
 : xAjzvt9Q : Resist_Elemental
 : eaBjVpAO : Resist_Magical
 : b1QUsSms : Resist_Physical
 : 80BENuzN : RespawnHpPercent
 : tmoTEVXp : Rooted
 : 8uembx4b : RunCurrencyMultiplier
 : y6RlHjGn : ShieldGainMultiplier
 : Gxybl3Fm : ShopCostMultiplier
 : DU2fLEuz : Stun
 : LCdQDEzY : StunOnHitChance
 : XUvtRNhO : StunResist
 : 8Yav9TWM : TrinketCurrencyMultiplier
 : zhfm1nvz : UnrankedDifficultyLevel
 : 5HBb7S1f : UsablePower
 : xRrIClIe : Weakness_Magical
 : MbaQWCJl : Weakness_Physical
 : rhL5m4V1 : Weakness_Smite
XP : RPXu6D7I : Xp
 : l6KzwBB0 : Smite_Damage_Stat
Alchemist : 6Tc8lkP4 : Alchemist_Set_Stat
Ambusher : kTdTlQPT : Ambusher_Set_Stat
Ancient : Dvrp4P6W : Ancient_Set_Stat
Bastion : 6JCxw1nR : Bastion_Set_Stat
Contaminated : znVWEKB1 : Contaminated_Set_Stat
Curios : tkEQFO93 : Curios_Set_Stat
Enchanted : 39B84CUc : Enchanted_Set_Stat
Enchanted : 3q6veo6B : ExpertBinder_Set_Stat
Fabled : rdfKyT1H : Fabled_Set_Stat
Frigid : YLUFXImO : Frigid_Set_Stat
Inventions : 4ThwfJlB : Inventions_Set_Stat
Kwilling Hoarder : 92fJITIs : KwillingHoarder_Set_Stat
Molten : Aq4R5Hl7 : Molten_Set_Stat
Mythos : x3mB7f2E : Mythos_Set_Stat
Orblord : 3Ou8Lx00 : Orblord_Set_Stat
Pincushion : j5fTCMPd : Pincushion_Set_Stat
Precision : hqrnJm1B : Precision_Set_Stat
Precision : 7jRKQfkN : Reaver_Set_Stat
Sanguine : xesV8rVa : Sanguine_Set_Stat
Shadow : FUr05zNM : Shadow_Set_Stat
Shocking : REYzWKob : Shocking_Set_Stat
Starwalker : vHE14dgd : Starwalker_Set_Stat
Striker : mfKDfKsN : Striker_Set_Stat
Swashbuckler : BkEX2Osj : Swashbuckler_Set_Stat
Swift : 7VoSJCQb : Swift_Set_Stat
Thaumaturge : R2XKNSrO : Thaumaturge_Set_Stat
Thunderlord : 4TYgmonl : Thunderlord_Set_Stat
Tainted Heart : S9V73F7x : Verdant_Set_5_DamageMult_Stat
Tainted Heart : kYkgmOD1 : Verdant_Set_Stat
Vigorous : jh8cQAWM : Vigorous_Set_Stat
Bastion : aV0uwLwE : Warden_Set_Stat
Will Collector : OlX8E0Bg : WillCollector_Set_Stat
 : PRT1pX5D : FindMult_BigAttacks_Stat
 : kz7xv5Wq : FindMult_Bleed_Stat
 : qqf4TBxa : FindMult_BurnShrine_Stat
 : jQTead3o : FindMult_Burn_Stat
 : VsP2ynv6 : FindMult_ClassSpecific_Stat
 : DGkyOMJT : FindMult_CritSets_Stat
 : SgCXCYxR : FindMult_CritShrine_Stat
 : CA4mpNph : FindMult_Crit_Stat
 : 7eobXWtR : FindMult_FrostbiteShrine_Stat
 : K33vN1rP : FindMult_Frostbite_Stat
 : YyPjm5IT : FindMult_HaveDodge_Stat
 : FEVzrSd5 : FindMult_HaveMovementAbility_Stat
 : WKr0YIgd : FindMult_HaveMultiHit_Stat
 : I9N87oph : FindMult_HybridMagicPhys_Stat
 : 8aMbsOtz : FindMult_Kwilling_Stat
 : IU9887oS : FindMult_Magical_Stat
 : WKvXA6ok : FindMult_MagicSets_Stat
 : 5DTLmrmb : FindMult_MagicShrine_Stat
 : FztyK47p : FindMult_Orb_Stat
 : pVb96n9Q : FindMult_PhysicalSets_Stat
 : JnKNyb8D : FindMult_PhysicalShrine_Stat
 : LJxk6hNN : FindMult_Physical_Stat
 : bwwblJYp : FindMult_PoisonShrine_Stat
 : bveuveUe : FindMult_Poison_Stat
 : bgtM415Y : FindMult_S2Binding_Stat
 : H8ea7O5C : FindMult_Smite_Stat
 : 4VfoJer1 : FindMult_SpikedShrine_Stat
 : 7UdABbWD : FindMult_SpikedTakeHits_Stat
 : poGVOuzy : FindMult_UsableItem_Stat
 : 3jxlDT8Q : FindMult_WantCDR_Stat
 : 1dfOu46E : FindMult_WantDodge_Stat
 : 9Yr2SOs2 : FindMult_WantHealth_Stat
 : ColRUoQQ : FindMult_WantItem_Stat
 : JCwT0xmj : FindMult_WantMovement_Stat
 : ko9Rq2m1 : FindMult_WantWill_Stat
 : FanoRlpS : Beacon_CD_Stat
 : SoURlOTV : Beacon_CritChance_Stat
 : YmVQSIN0 : Beacon_Damage_Stat
 : OqS8coaV : Beacon_Mana_Stat
 : JL450UY2 : BlinkUpgrade_CD_Stat
 : TnfhYmFe : BlinkUpgrade_Mana_Stat
 : 0TB7R6s2 : ChainLightning_CD_Stat
 : 1TavWUQG : ChainLightning_CritChance_Stat
 : 0DflqLt4 : ChainLightning_CritDamage_Stat
 : uDcYWxcr : ChainLightning_DamagePer_Stat
 : KlLqKNxK : ChainLightning_Damage_Stat
 : 1eaM7rNc : ChainLightning_Mana_Stat
 : FlJetJbF : Cleave_CD_Stat
 : 6KQbXIQs : Cleave_CritChance_Stat
 : h2hESONJ : Cleave_Damage_Stat
 : 3mmEyghT : Cleave_Mana_Stat
 : Mrz1QYHp : ConeOfFrost_CD_Stat
 : 4muRkyL5 : ConeOfFrost_Damage_Stat
 : PHrOB2gl : ConeOfFrost_Mana_Stat
 : MOb7HdNv : Cultivate_CD_Stat
 : IOQauOj7 : Cultivate_ManaGain_Stat
 : sJM9CfoR : Cultivate_Mana_Multiplier_Stat
 : mqVUQBEP : Cultivate_Mana_Stat
 : nPTSp3zA : FireGrenade_CD_Stat
 : kC09jzUw : FireGrenade_CritChance_Stat
 : ayMapSj6 : FireGrenade_CritDamage_Stat
 : FXP6Cupg : FireGrenade_Damage_Stat
 : gKrWSp5L : FireGrenade_Mana_Stat
 : 3PYLo1dm : Invigorate_CD_Stat
Invigorate : 7TD4Q5o6 : Invigorate_DamageMult_Stat
 : 0QrjYnv0 : Invigorate_Mana_Stat
 : 4BO07rvl : Jinx_CD_Stat
 : 3IJdbSIT : Jinx_CritChance_Stat
 : GnRK3bIS : Jinx_CritDamage_Stat
 : oNrDIOWs : Jinx_DamagePerDread_Stat
 : 5ngHGNPw : Jinx_Damage_Stat
 : DxY3kHVl : Jinx_Mana_Stat
 : Fr9sV5j0 : Jinx_Mana_Vortex_Stat
 : BrJdtjr0 : MirrorImage_CD_Stat
 : 5xqtVYwj : MirrorImage_Mana_Stat
 : q0GtlFwk : Pilfer_CD_Stat
 : oOgX0apx : Pilfer_Mana_Stat
 : cV678Qap : PoisonCloud_CD_Stat
 : knl7UJ5T : PoisonCloud_CritChance_Stat
 : aARRvPnL : PoisonCloud_Damage_Stat
 : kerMIhax : PoisonCloud_Mana_Stat
 : oMTo2pWu : Pull_CD_Stat
 : FFzHmeb1 : Pull_CritChance_Stat
 : dWScbkQQ : Pull_CritDamage_Stat
 : KkNgL9nQ : Pull_Damage_Stat
 : Rt7YTCzq : Pull_Mana_Stat
 : UNAXUkel : Quicken_CD_Stat
 : L0SCtKk4 : Quicken_Mana_Stat
 : 3wx0GG8L : Restoration_CD_Stat
 : f3Yv3WIn : Restoration_Heal_Stat
 : hjeFxRp3 : Restoration_Mana_Stat
 : KcyRBp1N : ShieldWall_CD_Stat
 : OQ28xEWt : ShieldWall_Mana_Stat
 : 2ol4XjYE : ShieldWall_Shield_Stat
 : slY0FQIp : Smite_Healing_Stat
 : r0J9FA0N : SmokeBomb_CD_Stat
 : wIt8IesX : SmokeBomb_CritChance_Stat
 : sDIXBCTz : SmokeBomb_CritDamage_Stat
 : WhschAbk : SmokeBomb_Damage_Stat
 : s8zdvXyu : SmokeBomb_Mana_Stat
 : kcxtrl4X : Symbiote_CD_Stat
 : t1UNkH7N : Symbiote_CritChance_Stat
 : boWRe2PS : Symbiote_CritDamage_Stat
 : jD1yU06W : Symbiote_Damage_Stat
 : tLz9YA9F : Symbiote_EssenceForm_PassiveDamage_Stat
 : 0j7YnhhV : Symbiote_Mana_Stat
 : 8wFQYDB3 : Symbiote_SomaticPassiveDamage_Stat
 : V8hQhpmQ : Dazed_DamageTo_Stat
 : zjseWwnR : Hex_DamageTo_Stat
 : Ko000tem : Shattered_DamageTo_Stat
 : 3lmEpKrf : ShatteredWill_MaxStacks
Bead : fX94yq6A : Bead_Set_Stat
Magma Mastery : c9jf3nrH : C01_MagmaMiner_Set_Stat
Shuriken Mastery : IkrLk1hE : C02_Mosscloak_Set_Stat
Shardglobe Mastery : dddBsYPg : C03_Clairvoyant_Set_Stat
Weave Mastery : PXathdK4 : C04_Weaver_Set_Stat
Shield Mastery : w7Yrru1t : C05_Obelisk_Set_Stat
Star Mastery : ku6SRpCx : C07_StarCaptain_Set_Stat
Carved : zlXNnMYj : Carved_Set_Stat
Frostshade : h2Hkn2HU : Frostshade_Set_Stat
Halfcharm : UbQgpYMz : Halfcharm_Set_Stat
Old Friends : GdNQc49g : OldFriends_Set_Stat
Tainted Heart : 4WjkQbeH : TaintedHeart_Set_Stat
 : bApqE8wp : Bonk_CD_Stat
 : xnhqm3IK : LeapingStrike_CD_Stat
 : Nc6hUgVt : FlurryUpgrade_CD_Stat
 : bQTMMJs1 : FlurryUpgrade_CritChance_Stat
 : P6WpIq5G : FlurryUpgrade_CritDamage_Stat
 : CIeqjbup : FlurryUpgrade_Damage_Stat
 : uXhoLLnT : FlurryUpgrade_Mana_Stat
 : 4LJrf7Vq : HuntersDash_CD_Stat
 : o0xdzWak : HuntersDash_Mana_Stat
 : X5GcJ4q7 : PsychicPulse_CD_Stat
 : nsn13mC9 : PsychicPulse_CritChance_Stat
 : vFzkenuM : PsychicPulse_CritDamage_Stat
 : HAIplQ6T : PsychicPulse_Damage_Stat
 : KbPWrcQX : PsychicPulse_Mana_Stat
 : HmkrNt0l : AuraPower_Stat
 : 5p7Ukt7D : SpiritBomb_CD_Stat
 : C76gtRdX : SpiritBomb_CritChance_Stat
 : LWGv0mkT : SpiritBomb_CritDamage_Stat
 : aLOJbgmR : SpiritBomb_DamageFullCharge_Stat
 : EzU4zT1b : SpiritBomb_Damage_Stat
 : tBYcrYEg : SpiritBomb_Mana_Stat
 : HMzyvafY : Telekinesis_CD_Stat
 : FpRjPc1b : Telekinesis_CritChance_Stat
 : onBYGRMu : Telekinesis_CritDamage_Stat
 : qHJBo12v : Telekinesis_Damage_Stat
 : a7YBpcsw : Telekinesis_Mana_Stat
 : 4oGpOzsz : Constrict_CD_Stat
 : rTXJ0W2a : Constrict_CritChance_Stat
 : Lne45zmR : Constrict_CritDamage_Stat
 : 4HabNNpb : Constrict_DamagePerThread_Stat
 : ESuw9gjt : Constrict_Damage_Stat
 : cNxQFjeD : Constrict_Mana_Stat
 : CbOLx8Pr : Stitch_CD_Stat
 : hkRKGVlF : Stitch_CritChance_Stat
 : 5Ch2eqOQ : Stitch_CritDamage_Stat
 : wEBkAFep : Stitch_DamagePerThread_Stat
 : VnNUhgO6 : Stitch_Damage_Stat
 : 8eUSbB9a : Stitch_Mana_Stat
 : o7Iupgm1 : ThreadUpgrade_CD_Stat
 : R5lSqr31 : ThreadUpgrade_CritChance_Stat
 : lpwMldc4 : ThreadUpgrade_CritDamage_Stat
 : zpk1mCfQ : ThreadUpgrade_DamagePerThread_Stat
 : 3tn7BDf0 : ThreadUpgrade_Damage_Stat
 : GNPht68W : ThreadUpgrade_Mana_Stat
 : zYoJEhyc : ThreadUpgrade_PassiveDamage_Stat
 : ydWwl31r : BulwarkUpgrade_CD_Stat
 : IDwrFX2F : BulwarkUpgrade_CritChance_Stat
 : ULEkH9xh : BulwarkUpgrade_CritDamage_Stat
 : DxyTVbgQ : BulwarkUpgrade_Damage_Stat
 : 7ASn1VbL : BulwarkUpgrade_Mana_Stat
 : DhRwuVAa : SeismicSlam_CD_Stat
 : v36x8jTJ : SeismicSlam_CritChance_Stat
 : mIMWyCwK : SeismicSlam_CritDamage_Stat
 : tQDq2PsE : SeismicSlam_DamagePerFortitude_Stat
 : gPfaytFM : SeismicSlam_Damage_Stat
 : zxqwDQdj : ShieldBash_CD_Stat
 : QIcjNxAn : ShieldBash_CritChance_Stat
 : 0tuysvGP : ShieldBash_CritDamage_Stat
 : eH6bIG9l : ShieldBash_DamagePerShield_Stat
 : rFjX9anP : ShieldBash_Damage_Stat
 : dUkqwajC : ShieldBash_Mana_Stat
 : yWxdUuPu : Cryostasis_CD_Stat
 : IJI3I0Bh : Cryostasis_CritChance_Stat
 : gGHf2r60 : Cryostasis_CritDamage_Stat
 : D9sujyoD : Cryostasis_Damage_Stat
 : OhuwzRxa : Cryostasis_Mana_Stat
 : 7hJhSM7H : MissionLeader_CD_Stat
 : QLGQGdQb : MissionLeader_Mana_Stat
 : BOxUEyuS : Zap_CD_Stat
 : RMy7zNnM : Zap_CritChance_Stat
 : XDap4Qh0 : Zap_CritDamage_Stat
 : NUURbpUA : Zap_Damage_Stat
 : u8zjAfp2 : Zap_Mana_Stat
Sweep Damage : l4ymIUeP : ChiEruptionUpgrade_CD_Stat
Sweep Damage : NEaxORdb : ChiEruptionUpgrade_CritChance_Stat
Sweep Damage : 3mRaIRsx : ChiEruptionUpgrade_CritDamage_Stat
Sweep Damage : gcTtmbDJ : ChiEruptionUpgrade_Damage_Stat
Sweep Damage : fUXfAXwo : ChiEruptionUpgrade_MagicalDamage_Stat
Sweep Damage : uRzl2H2M : ChiEruptionUpgrade_Mana_Stat
Sweep Damage : 8ctoCY21 : ChiEruptionUpgrade_PhysicalDamage_Stat
 : NvheHx2f : InfusedFistUpgrade_CD_Stat
Attack : uqWPuL6r : InfusedFistUpgrade_CritChance_Stat
Attack : X6nYGESe : InfusedFistUpgrade_CritDamage_Stat
 : UtFcUMPs : InfusedFistUpgrade_Mana_Stat
Attack : JkdE6FIF : InfusedFistUpgrade_PrimaryDamage_Stat
Attack : fRQIMIkb : InfusedFistUpgrade_SecondaryDamage_Stat
Attack : wmUEYvCT : RunicStrikeUpgrade_CD_Stat
Attack : pEagIyBv : RunicStrikeUpgrade_CritChance_Stat
Attack : dWfKjkHJ : RunicStrikeUpgrade_CritDamage_Stat
Attack : hJ5ocEmj : RunicStrikeUpgrade_Damage_Stat
Attack : g015bkDb : RunicStrikeUpgrade_MagicDamage_Stat
Attack : M1uw9fr6 : RunicStrikeUpgrade_Mana_Stat
Attack : LTh8kyoN : RunicStrikeUpgrade_PhysicalDamage_Stat
Sweep Damage : asAEpqEs : CelestialRazorUpgrade_CD_Stat
Sweep Damage : 3R7fxpJH : CelestialRazorUpgrade_CritChance_Stat
Sweep Damage : uQv6HGGN : CelestialRazorUpgrade_CritDamage_Stat
Sweep Damage : W0sqYqpv : CelestialRazorUpgrade_Damage_Stat
Sweep Damage : S0scECOx : CelestialRazorUpgrade_Mana_Stat
Sweep Damage : XI8RV9jb : ImpaleUpgrade_CD_Stat
Sweep Damage : 8TtHLSe0 : ImpaleUpgrade_CritChance_Stat
Sweep Damage : WHdCdxfn : ImpaleUpgrade_CritDamage_Stat
Sweep Damage : IGXjyjHA : ImpaleUpgrade_Damage_Stat
Sweep Damage : ytwfS4oc : ImpaleUpgrade_Mana_Stat
Sweep Damage : Urg1CEX4 : WhirlwindUpgrade_CD_Stat
Sweep Damage : wICbg62r : WhirlwindUpgrade_CritChance_Stat
Sweep Damage : gYObLWLn : WhirlwindUpgrade_CritDamage_Stat
Sweep Damage : jSWUChWO : WhirlwindUpgrade_Damage_Stat
Sweep Damage : n5hSgO2V : WhirlwindUpgrade_Mana_Stat
Heat Damage : GzUrFJYy : C01_ClassPassive_Heat_DamageMult_Stat
 : aSsK86wn : C01_ClassPassive_Heat_MaxStacks
 : aAmru8TL : C02_Shuriken_Damage_Stat
 : frCb8vll : C02_Shuriken_MaxStacks
 : MCtBHp8l : C03_HazardAura_Damage_Stat
 : XM58thjU : C05_Momentum_Damage_Stat
 : GUBR5YYe : C05_Momentum_Max_Stat
 : MuPRWEeo : C07_SentinelDrone_Damage_Stat
Invigorate : OBbq2Wzr : C09_Empyrean_Velocity_Stat
Unstable Brew : U0K4mqkv : Potion_Rare_PowerIntoDamageReduction_DamageMult_Stat
Potion of Power : 19n1lQEq : Potion_Uncommon_Power_DamageMult_Stat
 : HLOOpgxp : BonkUpgrade_CritChance_Stat
 : 0eofV3aX : BonkUpgrade_CritDamage_Stat
 : 5aT5adq9 : BonkUpgrade_Damage_Stat
 : fU0mf5Qd : BonkUpgrade_Mana_Stat
 : 2YOXx6hc : BonkUpgrade_UpgradeChance_BonkCrit_Stat
 : wOxTpMcs : BonkUpgrade_UpgradeChance_BonusDamage_Stat
 : nBcYhKL0 : BonkUpgrade_UpgradeChance_ManaGain_Stat
 : 4TeO9zIr : BonkUpgrade_UpgradeLimit_Stat
 : 4R56ac4u : C01LeapingStrike_UpgradeChance_AddIncomingDamage_Stat
 : oNspAtuz : C01LeapingStrike_UpgradeChance_Shielding_Stat
 : xFrL2kdm : LeapingStrike_CritChance_Stat
 : cEHfHOVH : LeapingStrike_CritDamage_Stat
 : LP2BQtpP : LeapingStrike_Damage_Stat
 : F0uRK52d : LeapingStrike_Mana_Stat
 : Y3ALV5oh : C01Smash_UpgradeChance_ReduceCooldownOnKill_Stat
 : KmyPprbh : Smash_CD_Stat
 : WzMkMABD : Smash_CritChance_Stat
 : oC5LnVp8 : Smash_CritDamage_Stat
 : SszdTrQ0 : Smash_Damage_Stat
 : L6hGomVe : Smash_ReduceManaCost_Stat
 : xTE3lTng : ThrowUpgrade_Legendary_PoisonShot_Damage_Stat
 : wS3n3pNX : ThrowUpgrade_CD_Stat
 : l5k8kuUg : ThrowUpgrade_CritChance_Stat
 : TAQDgUbS : ThrowUpgrade_CritDamage_Stat
 : G7Yzfw8x : ThrowUpgrade_Damage_Stat
 : PNDPAvkA : ThrowUpgrade_Mana_Stat
 : R6UYBM1s : SeismicSlam_Epic_Mana_Stat
Decayed Binding : 17cFc3Me : VestigeAll_Common_BuffThenDebuff_DamageMult_Stat
Decayed Binding : rcFVyVFY : VestigeAll_Rare_APFirstCast_DamageMult_Stat
Hatched : WH3OSgmw : VestigeAll_Rare_ErmongsEgg_Stat
 : wFOyhILr : VestigeAll_Rare_GlassCannon_Damage_Stat
 : VAxkIvTK : VestigeAll_Rare_OnDodgeBoost_Stat
```

## VestigeSetDatas

```
Alchemist : bcNDIrjc : Alchemist_Set
Ambusher : ASpeHG7Q : Ambusher_Set
Ancient Wisdom : GP59FVmT : Ancient_Set
Bastion : MvlGq2aW : Bastion_Set
Venomous : EBJuVU52 : Contaminated_Set
Curios : ws4DsPkT : Curios_Set
Enchanted : juQzy0o7 : Enchanted_Set
Expert Binder : SCr5g6Gs : ExpertBinder_Set
Fabled : MuP9mM6p : Fabled_Set
Everfrost : AywsBXAu : Frigid_Set
Inventor : VnKJ7HSA : Inventions_Set
Kwilling Hoarder : TSUVJDR1 : KwillingHoarder_Set
Molten : EPk2Xnxw : Molten_Set
Mythos : VEXUOhjy : Mythos_Set
Orb Lord : vW2lI2lu : Orblord_Set
Pincushion : oF3sEJVa : Pincushion_Set
Precision : k2wjbkJw : Precision_Set
Reaver : xjchaInC : Reaver_Set
Eviscerator : mHeRElOU : Sanguine_Set
Shadow : WsBWDvlA : Shadow_Set
Shocking : EO93crVL : Shocking_Set
Starwalker : NpKF50Qk : Starwalker_Set
Striker : 1TCUrNdP : Striker_Set
Treasure Hunter : 07QVEcBn : Swashbuckler_Set
Swift : cj9a0JJO : Swift_Set
Thaumaturge : 7MYcWLxG : Thaumaturge_Set
Stormking : fA6hdptB : Thunderlord_Set
Verdant : cDcuJx39 : Verdant_Set
Vigorous : Ug97Wtqr : Vigorous_Set
Warden : lRtjWvJj : Warden_Set
Will Collector : PT9LC9hb : WillCollector_Set
Beads of Power : P2UV1pfc : Bead_Set
Magma Mastery : gPbhU1u0 : C01_MagmaMiner_Set
Shuriken Mastery : c0SoKXeA : C02_Mosscloak_Set
Shardglobe Mastery : Oau5U3I1 : C03_Clairvoyant_Set
Weave Mastery : TDf9IUKp : C04_Weaver_Set
Shield Mastery : 7GGV3Boc : C05_Obelisk_Set
Star Mastery : vCCQhysL : C07_StarCaptain_Set
Carved : mNDbmlRK : Carved_Set
Frostshade : syYmsqCH : Frostshade_Set
Halfcharms : g87U0Ieu : Halfcharm_Set
Old Friends : 8xBIHDMF : OldFriends_Set
Tainted Heart : sFP24DqC : TaintedHeart_Set
```

## StatusEffectDatas

```

 : TU6dnFjb : PlayerMinHp_StatusEffect
 : aD2dOgpW : ProloguePlayerMovement_StatusEffect
Ink Decay : 3DAA8n0f : Blight_InkDecay_StatusEffect
 : pSYXgLXn : DailyChallengeEnemyPowerUp_StatusEffect
Unranked Mode : LgUrpduc : BaneDummy_StatusEffect
Unranked Mode : UyFmO7gX : BaneEnemyMoreHealth3_StatusEffect
Unranked Mode : UmOUFVCo : BaneEnemyMoreHealth_StatusEffect
Second Phase : uUISyJIy : Bane_EnemyBossRemoveEffectsHalfHealth_IncreaseDamage_StatusEffect
Second Phase : 3eFT5Yx5 : Bane_EnemyBossRemoveEffectsHalfHealth_StatusEffect
Shimmering Barricade : 1cTebFqM : Bane_EnemyBossShieldEveryOtherTurn_Manager_StatusEffect
Shimmering Barricade : M129AXYf : Bane_EnemyBossShieldEveryOtherTurn_ShieldCheck_StatusEffect
Gunkfilled : Bk7XvfJa : Bane_EnemyCreateLargeGunkOnDeath_StatusEffect
Final Chapters : nvbC2sUp : Bane_EnemyDamageOverTime_DamageSpeed_StatusEffect
Final Chapters : kwy6HKs1 : Bane_EnemyDamageOverTime_Manager_StatusEffect
Final Chapters : tx3hmOJY : Bane_EnemyDamageOverTime_StatusEffect
Inkshield : IoPup6dy : Bane_EnemyDamageResistanceRemoveWhenHit_DamageReduction_StatusEffect
Inkshield : oNNNtVc7 : Bane_EnemyDamageResistanceRemoveWhenHit_Manager_StatusEffect
Inkshell : 8L3ncxuX : Bane_EnemyDamageResistanceWhenHit_DamageReduction_StatusEffect
Inkshell : NBwazusE : Bane_EnemyDamageResistanceWhenHit_StatusEffect
Neverending Story : ST9QzOBc : Bane_EnemyHealBasedOnMissingHealth_StatusEffect
Bond from Beyond : qwHJjRt2 : Bane_EnemyShieldAlliesOnDeath_StatusEffect
Unranked Mode : 9kpJYG9S : Bane_FirstRunBook2ExtraDamage_StatusEffect
Unranked Mode : qXF9jbkm : Bane_FirstRunVillainExtraDamage_StatusEffect
Bombastic : 9ArUY9rz : Bane_PlayerCreateBombEachTurn_StatusEffect
Overstimulated : fXDU9RK5 : Bane_PlayerDamageTakenOnOrb_StatusEffect
Slow Start : 7yPkmDef : Bane_PlayerFirstTurnCombatDebuff_Debuff_StatusEffect
Slow Start : tlCx7IrK : Bane_PlayerFirstTurnCombatDebuff_Manager_StatusEffect
Writer's Block : 1JCx1V4U : Bane_PlayerIncreaseCostOfAbility_StatusEffect
Pacifism : L3r6q9ed : Bane_PlayerLosePowerOnKill_PowerDrain_StatusEffect
Pacifism : THoYo4co : Bane_PlayerLosePowerOnKill_StatusEffect
Blood Bound : loIfujbo : Bane_PlayerSlowPerMoney_Manager_StatusEffect
Heavy Pockets : zF0r1COR : Bane_PlayerSlowPerMoney_SlowEffect_StatusEffect
Blood Bound : pGPaAI64 : Bane_PlayerSlowUntilKill_Manager_StatusEffect
Blood Bound : J1pKFW7n : Bane_PlayerSlowUntilKill_SlowEffect_StatusEffect
Wit Thief : 9OVddjTu : Bane_PlayerWillLostOnOrb_LowerWill_StatusEffect
Wit Thief : j5q7ERwQ : Bane_PlayerWillLostOnOrb_Manager_StatusEffect
 : NEQlMjKc : RoundDamageIncrease_Artifact_StatusEffect
+10 <sprite name="Stat_MaxHp"><color=#e13a63><b>Max HP</b></color> : KLOk9M0a : Event_BloodMerchant_Totem_Blessing_StatusEffect
Leaking Ink : yMMRl53T : Event_BloodMerchant_Totem_Curse_StatusEffect
Despair : OykebTGu : Event_DarkKwill_Curse_StatusEffect
Despair : v0YkaWQ7 : Event_DarkKwill_MovementReduction_StatusEffect
Despair : 0UTYe48l : Event_DarkKwill_Vestige_LowerWill_StatusEffect
Kwill's Gratitude : HFTuB5p1 : Event_DarkKwill_Vestige_MaxHP_StatusEffect
 : tx84utKo : Event_DelayedGratification_BreakEgg_OmniDamage_StatusEffect
The Gilded Egg : XaYM67jl : Event_DelayedGratification_LegendaryFontCountdown_StatusEffect
The Gilded Egg : X6VrNMtQ : Event_DelayedGratification_RareFontCountdown_StatusEffect
Curse of Greed : xGXR7QbX : Event_LoanShark_GainLargeKwillingsAndDebuff_Debuff_StatusEffect
Shadowy Profits : kzvB4sPY : Event_LoanShark_PayKwillingsGainBuff_Buff_StatusEffect
A Little Lucky : Vs0CGNGE : Event_Lucky_MidRewardLowLuck_Luck_StatusEffect
Karma : q9J4Cgwl : Event_Lucky_NoRewardHighLuck_Luck_StatusEffect
Truesight : 82RH28T7 : Event_StatTrader_Critical_StatusEffect
One Hit Wonder : uJQnTgA2 : Event_StatTrader_HighCritDamageLowCritChance_StatusEffect
Vast Knowledge : YR3f57Jc : Event_StatTrader_Magic_StatusEffect
Immense Strength : qatpXKeb : Event_StatTrader_Physical_StatusEffect
 : rEAyzXKO : RankedDifficulty_10_NewMechanics_StatusEffect
 : XQpBBWXR : RankedDifficulty_12_Rage_Manager_StatusEffect
Guardian's Rage : Dy54InYM : RankedDifficulty_12_Rage_StatusEffect
 : 3tjRdQ1Q : RankedDifficulty_13_Movement_StatusEffect
 : PMaXtOWI : RankedDifficulty_17_ShopIncrease_StatusEffect
 : CMyoVMEI : RankedDifficulty_18_HealingShielding_StatusEffect
 : dmAQgQm6 : RankedDifficulty_19_MillstoneStart_StatusEffect
 : kUqntLrd : RankedDifficulty_19_PlayerStats_StatusEffect
 : nFXjW39f : RankedDifficulty_1_EnemyStatsUp_StatusEffect
 : Fwkk0zFQ : RankedDifficulty_20_Inkula_Counter_StatusEffect
Inkula's Domain : u9Wx7tPb : RankedDifficulty_20_Inkula_StatusEffect
 : zA4OhYDl : RankedDifficulty_20_JackOLauncher_Counter_StatusEffect
Bombbastic : ofEP0Gnv : RankedDifficulty_20_JackOLauncher_Manager_StatusEffect
 : au95la2L : RankedDifficulty_20_SpawnGuardians_StatusEffect
 : 40JwNRU5 : RankedDifficulty_20_StatusEffect
Malediction : Yuh5R974 : RankedDifficulty_20_WitchHex_Debuff_StatusEffect
Debug : HnTkx0Ke : RankedDifficulty_20_WitchHex_Setup_StatusEffect
Malediction : j1UAH2xB : RankedDifficulty_20_WitchHex_StatusEffect
 : evxEKIef : RankedDifficulty_3_NewTreasurePotMechanics_StatusEffect
 : RmSuLfc7 : RankedDifficulty_5_BossStatsUp_StatusEffect
 : xNB6AQul : RankedDifficulty_7_Reroll_StatusEffect
 : fYN4hrks : RankedDifficulty_9_MaxHP_StatusEffect
 : lgCX7qV1 : UnrankedDifficulty_0_StatusEffect
 : yrhQp8eJ : UnrankedDifficulty_1_StatusEffect
 : LhttwOv6 : UnrankedDifficulty_2_StatusEffect
 : m4AK05yy : UnrankedDifficulty_3_StatusEffect
 : nFRJOMI1 : UnrankedDifficulty_4_StatusEffect
 : eCm6koXH : UnrankedDifficulty_5_StatusEffect
 : nN0kl8ku : UnrankedDifficulty_6_StatusEffect
 : Bd4Hsl4x : UnrankedDifficulty_7_StatusEffect
 : hmU1Oux8 : UnrankedDifficulty_8_StatusEffect
 : yk4RwYnS : UnrankedDifficulty_ReduceEnemyAttack20Percent_StatusEffect
 : vwWfCXQ9 : UnrankedDifficulty_ReduceEnemyAttack60Percent_StatusEffect
 : KB98VwVn : Tier1Tracker_StatusEffect
 : lnWNBunm : Tier2Tracker_StatusEffect
 : 5r7Rz5Gl : Tier3Tracker_StatusEffect
Burn Damage : UTU2WCQe : StatUpgrade_AllClasses_Common_BurnDamage_StatusEffect
Crit Chance : VC4NyfPs : StatUpgrade_AllClasses_Common_CritChance_StatusEffect
Crit Damage : yTARpodX : StatUpgrade_AllClasses_Common_CritDamage_StatusEffect
Frostbite Damage : 1uVn1pdK : StatUpgrade_AllClasses_Common_FrostbiteDamage_StatusEffect
Magic Damage : IBGYAzVR : StatUpgrade_AllClasses_Common_MagicPower_StatusEffect
Restore HP : OW2qs9JM : StatUpgrade_AllClasses_Common_MaxHealth_StatusEffect
Physical Damage : orOc7dtU : StatUpgrade_AllClasses_Common_PhysicalPower_StatusEffect
Poison Damage : GLeduWEj : StatUpgrade_AllClasses_Common_PoisonDamage_StatusEffect
Spiked Damage : yadDC5VM : StatUpgrade_AllClasses_Common_SpikedDamage_StatusEffect
Omni Damage : sFTjpVN0 : StatUpgrade_AllClasses_Epic_AbilityPower_StatusEffect
Burn Damage : 0voOS29R : StatUpgrade_AllClasses_Epic_BurnDamage_StatusEffect
Crit Chance : SeOgSuG1 : StatUpgrade_AllClasses_Epic_CritChance_StatusEffect
Crit Damage : RwbMQ1P1 : StatUpgrade_AllClasses_Epic_CritDamage_StatusEffect
Frostbite Damage : yvUwyKv4 : StatUpgrade_AllClasses_Epic_FrostbiteDamage_StatusEffect
Magic Damage : R6tlN6Wr : StatUpgrade_AllClasses_Epic_MagicPower_StatusEffect
Max HP : OM7KzxCD : StatUpgrade_AllClasses_Epic_MaxHealth_StatusEffect
Movement : DYRnrCBD : StatUpgrade_AllClasses_Epic_Movement_StatusEffect
Physical Damage : otmlIocd : StatUpgrade_AllClasses_Epic_PhysicalPower_StatusEffect
Poison Damage : 97mttlHm : StatUpgrade_AllClasses_Epic_PoisonDamage_StatusEffect
Shielding : 0WRbVhF6 : StatUpgrade_AllClasses_Epic_Shielding_StatusEffect
Spiked Damage : 1TCDrpyL : StatUpgrade_AllClasses_Epic_SpikedDamage_StatusEffect
Omni Damage : 0q5KCXXs : StatUpgrade_AllClasses_Legendary_AbilityPower_StatusEffect
Crit Chance : U2QvVuMn : StatUpgrade_AllClasses_Legendary_CritChance_StatusEffect
Crit Damage : NnKo8eAj : StatUpgrade_AllClasses_Legendary_CritDamage_StatusEffect
Magic Damage : K4GofAzM : StatUpgrade_AllClasses_Legendary_MagicPower_StatusEffect
Max HP : HNqJU95k : StatUpgrade_AllClasses_Legendary_MaxHealth_StatusEffect
Physical Damage : GllH81F4 : StatUpgrade_AllClasses_Legendary_PhysicalPower_StatusEffect
Shielding : uG5s3cu5 : StatUpgrade_AllClasses_Legendary_Shielding_StatusEffect
Will Per Turn : os7lJzuS : StatUpgrade_AllClasses_Legendary_WillPerTurn_StatusEffect
Omni Damage : JE2AVNqQ : StatUpgrade_AllClasses_Rare_AbilityPower_StatusEffect
Burn Damage : K6Vbvy0n : StatUpgrade_AllClasses_Rare_BurnDamage_StatusEffect
Crit Chance : 3OnoO0kq : StatUpgrade_AllClasses_Rare_CritChance_StatusEffect
Crit Damage : kHFoqEHu : StatUpgrade_AllClasses_Rare_CritDamage_StatusEffect
Frostbite Damage : Mud0wgh8 : StatUpgrade_AllClasses_Rare_FrostbiteDamage_StatusEffect
Magic Damage : 8oVqUHu4 : StatUpgrade_AllClasses_Rare_MagicPower_StatusEffect
Max HP : Wsy0urYT : StatUpgrade_AllClasses_Rare_MaxHealth_StatusEffect
Movement : udScdv8A : StatUpgrade_AllClasses_Rare_Movement_StatusEffect
Physical Damage : N4cAeP4j : StatUpgrade_AllClasses_Rare_PhysicalPower_StatusEffect
Poison Damage : 2ahSVcyp : StatUpgrade_AllClasses_Rare_PoisonDamage_StatusEffect
Shielding : MnF3qSsb : StatUpgrade_AllClasses_Rare_Shielding_StatusEffect
Spiked Damage : prn65UIB : StatUpgrade_AllClasses_Rare_SpikedDamage_StatusEffect
Omni Damage : 1cUyqpEU : StatUpgrade_AllClasses_Uncommon_AbilityPower_StatusEffect
Burn Damage : B5Gl1Ofy : StatUpgrade_AllClasses_Uncommon_BurnDamage_StatusEffect
Crit Chance : zdHWBLOB : StatUpgrade_AllClasses_Uncommon_CritChance_StatusEffect
Crit Damage : Kw2Ok2Hz : StatUpgrade_AllClasses_Uncommon_CritDamage_StatusEffect
Frostbite Damage : XwDAGVCa : StatUpgrade_AllClasses_Uncommon_FrostbiteDamage_StatusEffect
Magic Damage : QlGaErxw : StatUpgrade_AllClasses_Uncommon_MagicPower_StatusEffect
Restore HP : jHyjy8U7 : StatUpgrade_AllClasses_Uncommon_MaxHealth_StatusEffect
Movement : 0Rvlu8TW : StatUpgrade_AllClasses_Uncommon_Movement_StatusEffect
Physical Damage : 4C4KoHE1 : StatUpgrade_AllClasses_Uncommon_PhysicalPower_StatusEffect
Poison Damage : M6R7hQfe : StatUpgrade_AllClasses_Uncommon_PoisonDamage_StatusEffect
Spiked Damage : GeA8dxHA : StatUpgrade_AllClasses_Uncommon_SpikedDamage_StatusEffect
Crimson Bloodline : wggmVCX1 : StatUpgrade_Vampire_Common_AbilityPower_StatusEffect
Crimson Bloodline : AgFo74Ho : StatUpgrade_Vampire_Epic_AbilityPower_StatusEffect
Crimson Bloodline : MH8PCrqK : StatUpgrade_Vampire_Legendary_AbilityPower_StatusEffect
Crimson Bloodline : VMjrLQr7 : StatUpgrade_Vampire_Rare_AbilityPower_StatusEffect
Crimson Bloodline : UlGu8bP9 : StatUpgrade_Vampire_Uncommon_AbilityPower_StatusEffect
 : g1NV83w3 : CannotDropAnyVestige_StatusEffect
 : BK3Qtrf3 : DynamicStat_StatusEffect
 : RCzzDNs5 : FlattenDraftAndItemSpawnRarity_StatusEffect
 : LaIgnX1T : SpawnLastTwoWavesTogether_StatusEffect
Soulless : 4z4KbazR : WasSpawnedByAbility_StatusEffect
Alchemist : MNhCWMJY : Alchemist_Set_2_StatusEffect
 : 6ncLGehG : Alchemist_Set_4_StatusEffect
 : BD3Ljxef : Alchemist_Set_6_StatusEffect
Ambusher : T8B31hQK : Ambusher_Set_4_StatusEffect
Ambusher : pLvH63bt : Ambusher_Set_6_StatusEffect
Ambusher : rQvRv8VI : Ambusher_Set_8_StatusEffect
 : OKuOkAKq : Ancient_Set_2_StatusEffect
 : aWxRN1fv : Ancient_Set_3_StatusEffect
 : CXW1PkJ3 : Ancient_Set_4_StatusEffect
Bastion : fQVeQ1em : Bastion_Set_1_StatusEffect
Bastion : rH6JjBOO : Bastion_Set_2_StatusEffect
Bastion : rLWm2IGB : Bastion_Set_3_StatusEffect
Venomous : 50x8BSyc : Contaminated_Set_2_StatusEffect
Venomous : MKGKJdco : Contaminated_Set_3_StatusEffect
Venomous : C02OzkgV : Contaminated_Set_6_StatusEffect
Mythos : pBPrA9Nx : Curios_Set_4_StatusEffect
Enchanted : t3zKyXTt : Enchanted_Set_2_StatusEffect
Enchanted : D83P3tPO : Enchanted_Set_3_StatusEffect
Enchanted : O4spRATu : Enchanted_Set_5_StatusEffect
Enchanted : 9dDD0Jt9 : Enchanted_Set_7_StatusEffect
 : rsYM27fH : ExpertBinder_Set_2_StatusEffect
 : UrMNSBOK : ExpertBinder_Set_3_StatusEffect
 : uORb6tPU : ExpertBinder_Set_5_StatusEffect
 : EhWJVSSY : ExpertBinder_Set_9_StatusEffect
Fabled : 73edPIw4 : Fabled_Set_3_StatusEffect
Debug : bsRbR22J : Fabled_Set_4_Setup_StatusEffect
Fabled : swK6HT03 : Fabled_Set_4_StatusEffect
Fabled : 2pDjEU6q : Fabled_Set_6_StatusEffect
Everfrost : bulDPEAY : Frigid_Set_2_StatusEffect
Everfrost : 3JDbvwJX : Frigid_Set_3_StatusEffect
Everfrost : dcP44CAg : Frigid_Set_6_IncreasedDamageTo_StatusEffect
Everfrost : HyMqWrB5 : Frigid_Set_6_StatusEffect
Inventor : TL3fASDR : Inventions_Set_2_StatusEffect
Inventor : aKqYMcAC : Inventions_Set_3_StatusEffect
Inventor : VwXnHR8o : Inventions_Set_4_StatusEffect
Kwilling Hoarder : jW1GUD9n : KwillingHoarder_Set_2_StatusEffect
Kwilling Hoarder : Bk4pO806 : KwillingHoarder_Set_3_StatusEffect
Kwilling Hoarder : wn67KaOE : KwillingHoarder_Set_6_StatusEffect
Molten : dRbIrFcN : Molten_Set_2_StatusEffect
Molten : o6z5Rg8v : Molten_Set_3_StatusEffect
Molten : JwTQzzm9 : Molten_Set_6_StatusEffect
Molten : c5MfcVk3 : Molten_Set_9_StatusEffect
Mythos : s2Cm9F4J : Mythos_Set_2_StatusEffect
Mythos : FfY36JGV : Mythos_Set_4_StatusEffect
Mythos : oJ0VXgb4 : Mythos_Set_6_StatusEffect
Mythos Combats : e6QlYh9K : Mythos_Set_Counter_StatusEffect
Orb Lord : Gr1zAfq1 : Orblord_Set_2_StatusEffect
Orb Lord : RcnnmPFS : Orblord_Set_3_StatusEffect
Orb Lord : SGWBTsmq : Orblord_Set_6_StatusEffect
Pincushion : sJAGP4Nh : Pincushion_Set_2_StatusEffect
Punctured : efvjLrjt : Pincushion_Set_3_IncomingDamageIncrease_StatusEffect
Pincushion : 7xVcSozw : Pincushion_Set_3_StatusEffect
Pincushion : g3TKqPat : Pincushion_Set_6_StatusEffect
Precision : xwMSGhK9 : Precision_Set_2_StatusEffect
Precision : OG823xW7 : Precision_Set_3_StatusEffect
Precision : O27kGoxd : Precision_Set_5_StatusEffect
Precision : nHznAuaa : Precision_Set_7_StatusEffect
Reaver : 1ApI0cFn : Reaver_Set_2_StatusEffect
Reaver : fdpgFIRw : Reaver_Set_3_StatusEffect
Reaver : c94YJBUv : Reaver_Set_5_StatusEffect
Reaver : SP6tpFWf : Reaver_Set_8_StatBoost_StatusEffect
Reaver : l1yOAjTs : Reaver_Set_8_StatusEffect
Eviscerator : w8anMl07 : Sanguine_Set_2_StatusEffect
Eviscerator : 38Ypc5te : Sanguine_Set_3_StatusEffect
Eviscerator : V86BwfEb : Sanguine_Set_6_StatusEffect
Shadow : EFMA6sVP : Shadow_Set_2_StatusEffect
Shadow : LWvNf0ed : Shadow_Set_3_StatusEffect
Shadow : N0DELBPf : Shadow_Set_5_StatusEffect
Shadow : D9Vro6XH : Shadow_Set_7_StatusEffect
Starwalker : KDtjTv5P : Starwalker_Set_2_StatusEffect
Starwalker : UKPUnwdF : Starwalker_Set_4_StatusEffect
Starwalker : dozFY6eI : Starwalker_Set_7_StatusEffect
Striker : g45qjBSz : Striker_Set_2_StatusEffect
Striker : et0ENDqe : Striker_Set_3_StatusEffect
Striker : 4hzgj46z : Striker_Set_5_StatusEffect
Striker : RbpQkjq3 : Striker_Set_7_StatusEffect
Treasure Hunter : EB1IGNY0 : Swashbuckler_Set_2_StatusEffect
Treasure Hunter : geIfNv0b : Swashbuckler_Set_4_StatusEffect
Treasure Hunter : z1qqIANm : Swashbuckler_Set_7_StatusEffect
Swift : PeSrOag9 : Swift_Set_2_StatusEffect
Swift : j4FU4htI : Swift_Set_3_StatusEffect
Swift : U2whSRqI : Swift_Set_4_StatusEffect
Thaumaturge : r12ocDKz : Thaumaturge_Set_2_StatBoost_StatusEffect
Eviscerator : GvHLkNqo : Thaumaturge_Set_2_StatusEffect
Thaumaturge : loPSQq5k : Thaumaturge_Set_4_StatBoost_StatusEffect
Eviscerator : 4qJPD2CV : Thaumaturge_Set_4_StatusEffect
Eviscerator : Ab6Kckzt : Thaumaturge_Set_6_StatusEffect
Stormking : VKQIg6r3 : Thunderlord_Set_2_StatusEffect
Stormking : 1zuGMxU1 : Thunderlord_Set_3_StatusEffect
Stormking : EgNC7wgp : Thunderlord_Set_5_StatusEffect
Stormking : leKlnMmL : Thunderlord_Set_8_StatusEffect
Verdant : P7w6AQAm : Verdant_Set_3_StatusEffect
Verdant : ABGQOpJB : Verdant_Set_5_DamageMult_StatusEffect
Verdant : kmxkBGLI : Verdant_Set_5_StatusEffect
Verdant : HUkU2pOA : Verdant_Set_8_StatusEffect
Debug : uFR0v5aR : Verdant_Set_MaxHPIncrement_Setup_StatusEffect
Verdant : oM49VPbr : Verdant_Set_MaxHPIncrement_StatusEffect
Debug : shSeXBcz : Vigorous_InCombat_StatusEffect
 : oryqB5rb : Vigorous_Set_2_InCombat_StatusEffect
Vigorous : m5pm9lEA : Vigorous_Set_2_StatusEffect
Vigorous : clkMSJqI : Vigorous_Set_3_StatusEffect
Debug : AalbAMeV : Vigorous_Set_3_VigorGrantedTracker_StatusEffect
Vigorous : 35Mvv0RK : Vigorous_Set_5_StatusEffect
Bastion : KCKY3y22 : Warden_Set_2_StatusEffect
Bastion : anPy2gTm : Warden_Set_5_StatusEffect
Bastion : 8qagBNrV : Warden_Set_7_StatusEffect
Will Collector : MDWrkgWL : WillCollector_Set_2_StatusEffect
Will Collector : HgVbaGvo : WillCollector_Set_3_StatusEffect
Will Collector : eMt5U4uJ : WillCollector_Set_6_StatusEffect
 : XhJ8E4Jm : Trinket_BuffAlliesWhenTheyRevive_OnAlly_StatusEffect
 : 6QLTs7LR : Trinket_BuffAlliesWhenTheyRevive_OnReviver_StatusEffect
 : PIfP9gIY : Trinket_BuffAlliesWhenTheyRevive_StatusEffect
Blaze of Brigid : L0frDGew : Trinket_BurnFindIncreaseStack_BurnDamage_StatusEffect
Blaze of Brigid : uJ9zvjjf : Trinket_BurnFindIncreaseStack_Counter_StatusEffect
Blaze of Brigid : x3aTNC18 : Trinket_BurnFindIncreaseStack_IncreaseAmount_StatusEffect
 : 2vhFqVox : Trinket_BurnFindIncreaseStack_StatusEffect
 : YepKjUkD : Trinket_ChanceForLootOnEnemyDeath_StatusEffect
Crafted Clips of Extraction : C6abtlx7 : Trinket_CreateAdditionalOrbReceiveLessWill_SpawnOrb_StatusEffect
 : 42M4NCOW : Trinket_CreateAdditionalOrbReceiveLessWill_StatusEffect
 : GeYGBxRX : Trinket_FindS2Binding_CDR_StatusEffect
 : NzHhGfE2 : Trinket_FindS2Binding_Count_StatusEffect
 : EKX2enjI : Trinket_FindS2Binding_StatusEffect
 : ck8Op28N : Trinket_FontsReplaceHealingWithAP_StatusEffect
Crimson Bloodline : SBMw1WqP : Trinket_GainStatsOnEnemyDeath_Small_StatusEffect
 : 5Hp9U8XE : Trinket_ForceS2BookBonusOnSecondGuardian_Counter_StatusEffect
Crit Chance : JlFNPw84 : Trinket_ForceS2BookBonusOnSecondGuardian_CritChanceBuff_StatusEffect
Bounty of Sentient Beings - Crit Damage : 8qQJawgk : Trinket_ForceS2BookBonusOnSecondGuardian_CritDamageBuff_StatusEffect
 : yy6vlauI : Trinket_ForceS2BookBonusOnSecondGuardian_StatusEffect
 : hoX8q2t1 : Trinket_ForceS2BookSelection_StatusEffect
 : ctOeQmWX : Trinket_ForceS2BookSelection_VisitedBinding_StatusEffect
 : l76e8ugS : Trinket_ForceS2BookSelection_VisitedBreach_StatusEffect
 : u5e1hwQY : Trinket_ForceS2BookSelection_VisitedCarver_StatusEffect
 : AUNmfgRT : Trinket_ForceS2BookSelection_VisitedShrine_StatusEffect
 : Jr2pVmNv : Trinket_ForceS2BookSelection_WentFirst_StatusEffect
 : cnoDD8bu : Trinket_ForceS2BookSelection_WentSecond_StatusEffect
Eternal Frost of Arcturia : KzPzvk7H : Trinket_FrostbiteDamageOnHittingFrostbite_Counter_StatusEffect
Eternal Frost of Arcturia : u3CxsLbn : Trinket_FrostbiteDamageOnHittingFrostbite_DmgBoostCounter_StatusEffect
 : OkoGXAbp : Trinket_FrostbiteDamageOnHittingFrostbite_FrostbiteDamage_StatusEffect
Eternal Frost of Arcturia Complete : J3rbMn7w : Trinket_FrostbiteDamageOnHittingFrostbite_Functionality_StatusEffect
 : AlAUy9Fc : Trinket_FrostbiteDamageOnHittingFrostbite_StatusEffect
 : ceeNvSgA : Trinket_GainAPOnAbilityCastInBlight_AbilityPower_StatusEffect
Marker of the Unbound : dSV3stvC : Trinket_GainAPOnAbilityCastInBlight_Immunity_StatusEffect
Marker of the Unbound Blighted : 4JqX0X5S : Trinket_GainAPOnAbilityCastInBlight_StackCount_StatusEffect
 : 3VbR0Xpm : Trinket_GainAPOnAbilityCastInBlight_StatusEffect
Omni Power Enhancement : xjq3Lqkv : Trinket_GainAPOnAbilityCastInBlight_TempAP_StatusEffect
Dial of Fate : RgEtqh4O : Trinket_GainComplementaryEffectOnFontDraft_AddBleedDamage_StatusEffect
Dial of Fate : XOuhrhcu : Trinket_GainComplementaryEffectOnFontDraft_AddBurnDamage_StatusEffect
Dial of Fate : tRrCBprx : Trinket_GainComplementaryEffectOnFontDraft_AddCritChance_StatusEffect
Dial of Fate : 1Iq8ISKH : Trinket_GainComplementaryEffectOnFontDraft_AddCritDamage_StatusEffect
Dial of Fate : V7paRrYr : Trinket_GainComplementaryEffectOnFontDraft_AddFrostbiteDamage_StatusEffect
Dial of Fate : r3cbzHhT : Trinket_GainComplementaryEffectOnFontDraft_AddPoisonDamage_StatusEffect
Dial of Fate : 385mHOej : Trinket_GainComplementaryEffectOnFontDraft_AddSpikedDamage_StatusEffect
 : G9tDjIFh : Trinket_GainComplementaryEffectOnFontDraft_StatusEffect
 : Iml7RPQf : Trinket_GainCompoundedKwillingsOnCombatComplete_StatusEffect
 : zEwITreE : Trinket_GainGlyphOnUpgradeChunkUnlocked_StatusEffect
 : VsduDbVE : Trinket_GainLuckForCurrentDraftOnEachReroll_StatusEffect
Synergized : DGhFstu3 : Trinket_GainPowerOnClassPassiveUsage_AddWillMax_StatusEffect
 : oELLMxNz : Trinket_GainPowerOnClassPassiveUsage_StatusEffect
Synergy : YmHMueTf : Trinket_GainPowerOnClassPassiveUsage_Synergy_StatusEffect
 : l0vVoQjG : Trinket_GainPowerOppositeOfUsed_MagicalCheck_StatusEffect
 : 3pY1tQ8b : Trinket_GainPowerOppositeOfUsed_MagicalPower_StatusEffect
 : IUaR7mWE : Trinket_GainPowerOppositeOfUsed_MagicalStacks_StatusEffect
 : Cm5UeX3t : Trinket_GainPowerOppositeOfUsed_PhysicalCheck_StatusEffect
 : 9w26RuRL : Trinket_GainPowerOppositeOfUsed_PhysicalPower_StatusEffect
 : yY4ehBqp : Trinket_GainPowerOppositeOfUsed_PhysicalStacks_StatusEffect
 : tOUVDrRe : Trinket_GainPowerOppositeOfUsed_StatusEffect
Debug : hS9tFHXD : Trinket_GainStatsWhenOverUnderHalfHealth_APBuff_StatusEffect
 : IAhRF6QA : Trinket_GainStatsWhenOverUnderHalfHealth_Manager_StatusEffect
Debug : SmBjLhMb : Trinket_GainStatsWhenOverUnderHalfHealth_MaxHPBuff_StatusEffect
Wisdom : 8XK8Kerl : Trinket_GainStatusPowerWhenUsingStatus_BurnBuff_StatusEffect
 : T3r9o2Su : Trinket_GainStatusPowerWhenUsingStatus_Hex_StatusEffect
 : R0EkrJnU : Trinket_GainStatusPowerWhenUsingStatus_MagicalPower_StatusEffect
 : 5W1UjGXq : Trinket_GainStatusPowerWhenUsingStatus_Manager_StatusEffect
Wisdom : 4CzBWznW : Trinket_GainStatusPowerWhenUsingStatus_Wisdom_StatusEffect
 : vLbpI22f : Trinket_LegendaryFontAfterGuardian_Buff_StatusEffect
 : Ffqeygbh : Trinket_LegendaryFontAfterGuardian_Counter_StatusEffect
 : BHq4qTez : Trinket_LegendaryFontAfterGuardian_Manager_StatusEffect
Carved Talons of Cyn : DRbVlj2X : Trinket_PoisonReduceDecay_Counter_StatusEffect
Carved Talons of Cyn Complete : BeyeLswY : Trinket_PoisonReduceDecay_DamageCount_StatusEffect
Carved Talons of Cyn Complete : aWz88fxo : Trinket_PoisonReduceDecay_Damage_StatusEffect
 : uqNqykmj : Trinket_PoisonReduceDecay_StatusEffect
 : x0hLdy1u : Trinket_ShieldAlliesByUnspentWillAmount_StatusEffect
Essence of Quillion : K4g8z5Kc : Trinket_SpikedOnShield_Counter_StatusEffect
Essence of Quillion : kR4LjCPW : Trinket_SpikedOnShield_Functionality_StatusEffect
Essence of Quillion : b96Q4dPJ : Trinket_SpikedOnShield_SpikedDamage_StatusEffect
 : 71xy7eNH : Trinket_SpikedOnShield_StatusEffect
 : zEpKaDWW : Trinket_UpgradeOneRandomFontChoiceRarity_StatusEffect
 : OBVtc1w3 : Trinket_WillLaterInCombat_Buff_StatusEffect
 : xBl1ufMu : Trinket_WillLaterInCombat_Manager_StatusEffect
 : gyxrkz3m : Mutator_AllShopsAreLegendary_StatusEffect
Gym Rat : zYdpsToe : Mutator_BigPhysicalLowMagic_StatusEffect
 : FI7Tcj10 : Mutator_CleansingEnemies_StatusEffect
 : FAKtpRwR : Mutator_DoDamageHittingEnemies_StatusEffect
Swifty : x6wzTzWC : Mutator_ExtraMovement_StatusEffect
 : XF1Jm2HS : Mutator_GlassCannonEnemies_StatusEffect
Reaper's Touch : knkwCtSC : Mutator_LessMaxHP_StatusEffect
Unwilling : CbwdAeeM : Mutator_LessWill_StatusEffect
Reaper's Touch : W485xqTS : Mutator_LoseHPPerTurn_StatusEffect
Brawl : oYMFLaaX : Mutator_OrbsResetAllCooldown_StatusEffect
Gym Rat : HkQqGtXU : Mutator_RerollVestiges_StatusEffect
Understimulated : LGFzjQp0 : Mutator_ShieldOnOrb_StatusEffect
 : f25R4GoI : Mutator_StartWithParadigmShift_StatusEffect
Magical Shell : CF3h0D0c : Bane_S2_ElementalDamageResistanceWhenHit_MagDamageReduction_StatusEffect
Physical Shell : sS1VgOcf : Bane_S2_ElementalDamageResistanceWhenHit_PhysDamageReduction_StatusEffect
Inkshell : A1qaR3a4 : Bane_S2_ElementalDamageResistanceWhenHit_StatusEffect
High Gravity : 9A01SXLU : Bane_S2_ReducedFreemovement_MovementReductionPerTurn_StatusEffect
High Gravity : 95gu25mC : Bane_S2_ReducedFreemovement_StatusEffect
Stinging Wounds : pWNQsdbj : Bane_S2_ReducedHealing_StatusEffect
Tourist Trap : FBT4Iylx : Bane_S2_RemoveKwillingsWhenLeavingShop_KwRemoval_StatusEffect
Tourist Trap : 8yLShKET : Bane_S2_RemoveKwillingsWhenLeavingShop_StatusEffect
Powering Up : KusvXHSq : Generic_Countdown_PermaSelfAttackUp1_StatusEffect
Powering Up : s7bmowMD : Generic_Countdown_TemporarySelfAttackUp1_StatusEffect 1
 : xR9If7Rd : Generic_HUGE_Enemy_StatusEffect
Amplify : Vm26wNBq : ChannelerAmplify_AmplifyChanneled_StatusEffect
Amplify Enchanter : 7sR0pnxr : ChannelerAmplify_Channel_Helper_StatusEffect
 : MlURUEWE : ChannelerFire_DamageReflect_Base_StatusEffect
Cynder Cultist : RqAhay8w : ChannelerFire_DamageReflect_Channel_Helper_StatusEffect
Blazing Barrier : yxOM4DMx : ChannelerFire_DamageReflect_StatusEffect
 : cMu6Ph4Q : ChannelerManagerClearOnTurnOnly
 : RwIp5oKt : ChannelerResist_DamageResist_Base_StatusEffect
Barricade Blotter : E8tzamB5 : ChannelerResist_DamageResist_Channel_Helper_StatusEffect
Barricade Blotter : Wx5Fn4vJ : ChannelerResist_DamageResist_Channel_StatusEffect
Barricade : lkRJNrRY : ChannelerResist_DamageResist_StatusEffect
Rooted : 8MmQYghH : WeaknessChanneled_StatusEffect
 : 9FzbTpzp : TreasurePotEarly_0_GainRunCurrency_StatusEffect
 : qthulssB : TreasurePotEarly_25_GainRunCurrency_StatusEffect
 : gURhw2vK : TreasurePotEarly_50_GainRunCurrency_StatusEffect
 : LPLn2FTJ : TreasurePotEarly_75_GainRunCurrency_StatusEffect
 : RMqGefSs : TreasurePot_0_GainRunCurrency_StatusEffect
 : hVXpQQtA : TreasurePot_25_GainRunCurrency_StatusEffect
 : 8O7fgIzl : TreasurePot_50_GainRunCurrency_StatusEffect
 : zYRUlqy1 : TreasurePot_75_GainRunCurrency_StatusEffect
Quillion Plates : yzoCV6Td : TreasurePot_ApplyQuillionArmor_Manager_StatusEffect
Quillion Plates : rB6oKmyA : TreasurePot_ApplyQuillionArmor_StatusEffect
Treasure Pot : 3vyd3vuv : TreasurePot_FleeAndInfo_StatusEffect
Phase Shift : YaqjTjtF : Boss_PhaseChange_ImmunityAndDoTRemoval_Immunity_StatusEffect
Debug : pTedA0d4 : Miniboss_RankedSpawnTrigger_StatusEffect
Debug : l0ATslyo : Miniboss_RankedSpawn_Book1_StatusEffect
Debug : t1TP1TRp : Miniboss_RankedSpawn_Book2_StatusEffect
Debug : xE3emHbF : Miniboss_RankedSpawn_Book3_StatusEffect
Debug : FsvOerYJ : Miniboss_S2_RankedSpawnTrigger_StatusEffect
 : 7awbl71F : Villain_S2_RankedSpawn_SpawnMCMimicSecond_StatusEffect
 : xEvXuE5v : Villain_S2_RankedSpawn_SpawnMCMimicThird_StatusEffect
 : 4Ith5Pz2 : Villain_S2_RankedSpawn_SpawnMMMimicSecond_StatusEffect
 : K9q6w2Ww : Villain_S2_RankedSpawn_SpawnMMMimicThird_StatusEffect
 : JJSjE3Xw : Villain_S2_RankedSpawn_SpawnWVMimicSecond_StatusEffect
 : 1Nbac12k : Villain_S2_RankedSpawn_SpawnWVMimicThird_StatusEffect
Debug : CnExoHBu : MoreDamageWithRunGold_StatusEffect
Debug : hkLXsI5U : MoreDamageWithRunGold_StatusEffect_DamageMult
Debug : 7Cdm8gXd : MoreMaxHPLessRunGoldFInd_StatusEffect
Debug : N1tDTe4h : KwillingField_IncreaseRunCurrencyFind
Magical : Ac7AE49V : PerSegmentIncreaseMagicFind_StatusEffect
Beacon : OKmQahXd : Beacon_Base_StatusEffect
Debug : wyg1tIyT : Beacon_StatusEffect
Distant Blink : 6XHmqQGj : Blink_StatusEffect
Debug : WC8fQlrW : Shocked_DamageCounter_StatusEffect
Debug : g5VMgGQQ : Shocked_Decrementer_StatusEffect
Debug : lrJrbfe5 : Shocked_IsShocking_StatusEffect
Shocked : uHDbzkOF : Shocked_StatusEffect
 : GgUFjLS7 : Cultivate_StatusEffect
Invigorate : PYHTM6QL : Invigorate_Manager_StatusEffect
Invigorate : BIKy1mNO : Invigorate_StatusEffect
Debug : 2M1cgz7H : Dread_Remove_StatusEffect
Dread : zwf432vf : Dread_StatusEffect
Dread : IQHglS6V : Jinx_StatusEffect
Pilfered : hDShQv1j : Pilfer_StatusEffect
Restoration : v5U4vlG1 : Restoration_VFX_StatusEffect
Debug : WQ4fSt1d : ShieldWall_Retaliate_StatusEffect
Essence Form : Q0XO2Eo8 : Symbiote_EssenceForm_StatusEffect
Somatic Form : 2Pjy0ux3 : Symbiote_SomaticForm_StatusEffect
Debug : cV9gMVTP : Symbiote_StatusEffect
Bleed : DVeIq4E5 : Bleed_StatusEffect
Debug : jxkt0C24 : Bleed_Stopper_StatusEffect
Hemorrhage : HmJsvqVv : Hemorrhage_StatusEffect
Burn : sXmQNYjg : Burn_StatusEffect
Dazed : APBlzUep : Dazed_StatusEffect
Blur : k2tB73rv : Blur_StatusEffect
Unstable : xdWzM7EC : Global_EnemyAttackDown_1_FadesOnTurnEnd_StatusEffect
Inky Power : W6EC6j76 : Global_EnemyAttackUp_1_FadesOnTurnEnd_StatusEffect
Inky Might : c6TtKdWJ : Global_EnemyAttackUp_1_Permanent_StatusEffect
Inky Power : OTV9SqXK : Global_EnemyAttackUp_1_StatusEffect
Ensnared : 1dv77wqo : Ensnared_StatusEffect
Omni Damage Boost : VsfrBdHX : FindMult_BigAttacks_StatusEffect
 : OP0sDq3U : FindMult_Bleed_StatusEffect
Omni Damage Boost : ESLTDUUH : FindMult_Burn_StatusEffect
Omni Damage Boost : p9MbVazR : FindMult_Crit_StatusEffect
Omni Damage Boost : 0rSeYNWl : FindMult_Frostbite_StatusEffect
Omni Damage Boost : zKMPTJhS : FindMult_HaveDodge_StatusEffect
Omni Damage Boost : WPE43HRt : FindMult_HaveMovementAbility_StatusEffect
 : MsLzBtk8 : FindMult_HaveMultiHit_StatusEffect
Omni Damage Boost : RrOvdFS3 : FindMult_Kwilling_StatusEffect
Omni Damage Boost : nkFkb8o4 : FindMult_Magic_StatusEffect
Omni Damage Boost : lHkcL0pm : FindMult_Physical_StatusEffect
Omni Damage Boost : lwkHYfaM : FindMult_Poison_StatusEffect
Omni Damage Boost : eFvxaAcb : FindMult_SpikedTakeHts_StatusEffect
Omni Damage Boost : Qav4HSTR : FindMult_UsableItem_StatusEffect
Omni Damage Boost : kwHbvfAX : FindMult_WantCDR_StatusEffect
Omni Damage Boost : SdnMS4rM : FindMult_WantWill_StatusEffect
Frostbite : 2dpHccIe : Frostbite_StatusEffect
Frozen Flame : lhBAPc8y : FrozenFlame_StatusEffect
Hex : 2AnmI9L9 : Hex_StatusEffect
Invulnerable : J2SSoHGn : TutorialInvulnerable_StatusEffect
Debug : j2KVGneH : Marked_IsHit_StatusEffect
Marked : 9LI0FfDE : Marked_StatusEffect
Poisonous : fEqhJqC2 : Poisonous_StatusEffect
Poison : 8tv0K3jO : Poison_Double_StatusEffect
Poison : Fah6RPRF : Poison_StatusEffect
Resistant : IDNP916E : Resistant_StatusEffect
Rooted : lXhL1pMb : Rooted_Channeled_StatusEffect
Rooted : 55EUnqec : Rooted_StatusEffect
Sap : j6ezUzgh : Sap_StatusEffect
Shatter : aGSNnFVt : Shattered_StatusEffect
Debug : shdGCxqU : ShatteredWill_ProcNotifier
Shattered Will : OLLgbQX1 : ShatteredWill_StatusEffect
Spiked : HlcC1yBa : Spiked_StatusEffect
Stunned : oSYVEWyP : Stunned_NEVERAPPLYDIRECTLY_StatusEffect
Stun Progress : 7MjSkoXQ : StunProgress_NEVERAPPLYDIRECTLY_StatusEffect
Protector : XhKbQeRV : TurnToAllyKiller_StatusEffect
Aggression : J0Pge01W : TurnToAttacker_StatusEffect
Vigor : gy1CtS4A : Vigor_StatusEffect
Vulnerable : aOTD56OI : Vulnerable_StatusEffect
 : aJJMe114 : Bead_Set_4_StatusEffect
 : 17a0TmTv : Bead_Set_6_StatusEffect
 : erG6w1tr : Bead_Set_Burn_StatusEffect
 : sfVe0XE0 : Bead_Set_Counter_StatusEffect
 : SsbXhGF5 : Bead_Set_Frostbite_StatusEffect
 : L8Ol2n9J : Bead_Set_Poison_StatusEffect
 : Lhb0AwlK : Bead_Set_Spiked_StatusEffect
 : ttcgPI30 : C01_MagmaMiner_Set_3_StatusEffect
 : coLDlwur : C02_Mosscloak_Set_3_StatusEffect
 : KHSrr2Ec : C03_Clairvoyant_Set_3_StatusEffect
 : 6XwC0Y2k : C04_Weaver_Set_3_StatusEffect
 : vdLTkqK7 : C05_Obelisk_Set_3_StatusEffect
 : ffwhxcM3 : C07_StarCaptain_Set_3_StatusEffect
 : qKnruO9J : Carved_Set_3_StatusEffect
 : VdAxndm6 : Frostshade_Set_2_StatusEffect
 : xUfTcaJC : Frostshade_Set_4_StatusEffect
 : AcTJRm2o : Frostshade_Set_6_StatusEffect
 : 9FmHxNCt : Halfcharm_Set_2_StatusEffect
 : d5Pq6V3B : OldFriends_Set_3_StatusEffect
 : sVvsobBx : TaintedHeart_Set_3_StatusEffect
Bomber : g7qCLcGw : BossAffixBomber_StatusEffect
Grenadier : NEacCr32 : BossAffixGrenadier_StatusEffect
Gunker : SPKIhuEt : BossAffix_GunkDropper_StatusEffect
Elemental Attuned : MsQcvuog : BossAffix_ResistElementalWeakPhysical_StatusEffect
 : sTljaLNh : BossSuffixSpiky_StatusEffect
Team Captain : xyuKk8Bt : ChallengeBuff_EnemyShieldAlliesWhileAlive_StatusEffect
Martyr : lrOgUBRM : ChallengeBuff_AttackOnDeath_StatusEffect
Inkling Reversal : GgcQljbz : ChallengeBuff_AttackOnHit_StatusEffect
Beefy : EPV0QONU : ChallengeBuff_Beefy_Base_StatusEffect
Juggernaut : z4bOUuAG : ChallengeBuff_Juggernaut_Tier2_StatusEffect
Bomb Expert : kAdDeGkg : ChallengeBuff_BombEachTurn_StatusEffect
Revenge Bomb : SLhkD1gt : ChallengeBuff_BombOnDeath_StatusEffect
Blightbomb : gNxbh5Af : ChallengeBuff_Tier3_DamageExplosion_StatusEffect
 : 0G77d0ED : DEPRECATED_ChallengeBuffDodge_StatusEffect
Enraged : S8CbK0rP : ChallengeBuff_Rager_DamageBoost_StatusEffect
Rager : LAP49To9 : ChallengeBuff_Rager_StatusEffect
Rampager : knlejIlf : ChallengeBuff_Rampager_StatusEffect
Speedy : QN8oXycm : ChallengeBuffFast_StatusEffect
Final Breath : fe3JcXTk : ChallengeBuff_FinalBreath_StatusEffect
Overachiever : 8ch6AqB7 : ChallengeBuff_Overachiever_Manager_StatusEffect
Overachiever : yzyjwBjn : ChallengeBuff_Overachiever_StatusEffect
Overperformer : skzFhMH7 : ChallengeBuff_Overperformer_StatusEffect
Glass Cannon : sqgof87p : ChallengeBuff_GlassCannon_Base_StatusEffect
Iron Cannon : 7vL15LO2 : ChallengeBuff_IronCannon_Tier2_StatusEffect
Platinum Cannon : XbDnEtoy : ChallengeBuff_PlatinumCannon_Tier3_StatusEffect
Gunker : zTDqTr4p : ChallengeBuffGroup_GunkDropper_StatusEffect
Life Link : AadC3G7O : ChallengeBuff_Lifelink_StatusEffect
Inkdrain : 46N8jqOK : ChallengeBuff_Tier3_MaxHpReduction_PlayerStatus_StatusEffect
Debug : pqJIcY9S : ChallengeBuff_Tier3_MaxHpReduction_Setup_StatusEffect
Inkdrain : 8Bl8e93F : ChallengeBuff_Tier3_MaxHpReduction_StatusEffect
Phasing : 45RzDnqM : ChallengeBuff_Phasing_Base_StatusEffect
Phased : 4amvUIzM : ChallengeBuff_Phasing_DamageImmune_StatusEffect
Empowered Phasing : 32Sp6BOt : ChallengeBuff_Phasing_Tier3_Base_StatusEffect
Phase Powered : 87Gsws01 : ChallengeBuff_Phasing_Tier3_DamageBoost_StatusEffect
Phased : Dw2aILDk : ChallengeBuff_Phasing_Tier3_DamageImmune_StatusEffect
 : qkLcJtja : ChallengeBuff_Pristine_StatBoost_StatusEffect
Glass Jaw : bXIuCHLo : ChallengeBuff_Pristine_StatusEffect
Provoking : rgvUserN : ChallengeBuff_Provocateur_HitCheck_StatusEffect
Provocateur : Vu1pMuU8 : ChallengeBuff_Provocateur_StatusEffect
 : yMkS8UOe : ChallengeBuff_ResistBoth_ApplyRandom_Tier3_StatusEffect
Magic Prismatic Shell : qPEr5IVe : ChallengeBuff_ResistBoth_Magic_Tier3_StatusEffect
Physical Prismatic Shell : KIatR0yS : ChallengeBuff_ResistBoth_Physical_Tier3_StatusEffect
Magical Attuned : vh1d16vx : ChallengeBuff_ResistMagic_StatusEffect
Magical Shell : wyS1zuSr : ChallengeBuff_ResistMagic_Tier2_StatusEffect
Physical Attuned : lIj0lEm2 : ChallengeBuff_ResistPhysical_StatusEffect
Physical Shell : BPuXuOrP : ChallengeBuff_ResistPhysical_Tier2_StatusEffect
Decaying Touch : HxOhVvAV : ChallengeBuff_Venomous_StatusEffect
Inkrot : Yxh6yuIr : Venom_StatusEffect
Wildcard : 5UzawdeG : ChallengeBuff_Wildcard_StatusEffect
 : h0sreUJR : GroupAffix_AllGroupsBuff_StatusEffect
Vanguard : bdOkggbV : ChallengeBuff_BigShieldTurnOne_StatusEffect
Quill Augmentation : 1fcAKGS1 : ChallengeBuff_DamageReflect_Manager_StatusEffect
Quill Augmentation : eYD2j0Ic : ChallengeBuff_DamageReflect_StatusEffect
Cosmic Terror : xzNOaQRl : ChallengeBuff_PowerfulAfterTurns_Buff_StatusEffect
Cosmic Evolution : 0emlGGgc : ChallengeBuff_PowerfulAfterTurns_Manager_StatusEffect
Quillion Hybrid : lsjN1JdT : ChallengeBuff_ShieldAndDamageReflect_Manager_StatusEffect
Quillion Hybrid : KlRBYjaD : ChallengeBuff_ShieldAndDamageReflect_StatusEffect
Broodmaker : ATMP8hoD : ChallengeBuff_SpawnSlimpeEachTurn_StatusEffect
Infestation : gLUQGoTM : ChallengeBuff_Spawn1SlimpeOnDeath_StatusEffect
Infestation : C9hWje5C : ChallengeBuff_Spawn2SlimpeOnDeath_StatusEffect
Supportive Spindlecaster : b1ngYu53 : HealerRuleExplainer_StatusEffect
Root Channeler : eubqrAWU : RootChannelerRuleExplainer_StatusEffect
Root Channeler : p5yWxErT : RootChanneler_RuleExplainer_StatusEffect
Rooted : ODEQthd1 : SlowChanneled_StatusEffect
 : D13Q3a8U : ShieldChannelerStatusEffect
Vulnerable : fsKPT1nJ : VulnerableChanneler_StatusEffect
Armored Combatent : K69Mg3lN : FigmentShields_Countdown_GainShields_StatusEffect
Shielded Figment : Ej3MpFRp : FigmentShield_Passive_StatusEffect
Armored Combatent : IH0texAE : Generic_OnHit_GainShields_StatusEffect
Supportive Spindlecaster : qNFMWpW7 : SupportMage_Healer_Countdown_StatusEffect
 : wzxFyz6Y : Miniboss_Chomps_SpawnBiters2_StatusEffect
Safety in Numbers : 6WmnO81K : Miniboss_Chomps_SpawnBiters_StatusEffect
Big Swing : jA9fwzHU : BlightofHorror_BigSwing_StatusEffect
Armored : 4WzRuSde : Charger_Armored_StatusEffect
Unstable Reaction : Dec4kghY : Generic_OnHit_SelfAttackDown1_StatusEffect
Inkling's Aim : uOgvCpsw : RangedInkling_Passive_StatusEffect
Lifesteal : eTdlRNgO : Inkula_Lifesteal_StatusEffect
Counter Stance : fYnk0OjO : Razorshade_Counterattack_StatusEffect
Shield Spindlecaster : KoMd56BL : SupportMage_Shield_Passive_StatusEffect
Trouble is Brewing : OeIRoPQf : Inkpot_PoweringUpAoE_StatusEffect
Quillion Armor : yUyVUpqe : Quillion_Armored_StatusEffect
Quillion Regrow : tEd3OQTX : Quillion_Regrow_StatusEffect
 : KPlIadon : Quillion_StatusEffect
 : kNmltHXt : Slimpe_StatusEffect
 : phcIQmMs : SlimpeEgg_0Egg_StatusEffect
 : SkhfAwzg : SlimpeEgg_1Egg_StatusEffect
 : 0RIHRerL : SlimpeEgg_2Eggs_StatusEffect
Slimpe Egg : MJhIqYYz : SlimpeEgg_SpawnT1_StatusEffect
Slimpe Egg : mg9qNyQ3 : SlimpeEgg_SpawnT2_StatusEffect
Slimpe Egg : 28zoJjbI : SlimpeEgg_StatusEffect
Inky Power : D3aeUILW : BlightAttackUp_StatusEffect
Blighted Inkbomb : xzILbDO8 : BlightBomb_RuleExplainer_StatusEffect
Debug : eGmI2mum : BombRuleExplainer_StatusEffect
Debug : Keld7AJb : GroundGunkInfoAndDespawn_StatusEffect
Blighted : pBIHjSo5 : GroundGunk_HighRank_IncreaseDamageTaken_StatusEffect
Blighted Ink : 8aIyYd8Y : GroundGunk_HighRank_StatusEffectData
Blighted Ink : x0oA6x00 : GroundGunk_Info_StatusEffect
Blighted Ink : Meoxa9CF : GroundGunk_StatusEffectData
 : L0xR3Y9t : Bombbit_AboutToExplodeVisual_StatusEffect
It's Gonna Blow! : Mx3FrRsM : Bombbit_AboutToExplode_Explainer_StatusEffect
It's Gonna Blow! : YS7gmI2d : Bombbit_AboutToExplode_StatusEffect
Can Be Near Death : ENUKg3ll : CanBeNearDeath_AddHelperStatus_StatusEffect
Burrowed : uN8GaKEA : Burrower_Burrowed_StatusEffect
Recently Emerged : c6RfUQwJ : Burrower_RecentlyEmerged_StatusEffect
Counterattack : Opf01I2y : Generic_OnHit_ReturnDamage1_StatusEffect
Counterattack : saPMDrXX : Generic_OnHit_SelfAttackUp1_StatusEffect
Training Mode : uqBXcQ9K : SparringDummy_Counterattack_PerPlayer_StatusEffect
Training Mode : rzSwRFgE : SparringDummy_Counterattack_StatusEffect
Snaring Strike : f4kOyE2z : TangledKwill_RuleExplainer_StatusEffect
Barbed Banshee Spin : AMvznQCf : BarbedBanshee_SpinHelper_StatusEffect
Box of Ink : qDSLGq4h : Spawner_RuleExplainer_StatusEffect
Debug : rOdrA5wI : Spawner_SpawnBiter_StatusEffect
Absorbing Ink : NnrptGvC : Inkball_AOE_StatusEffect
Shifting Ink : 845NQxkU : Inkball_Resist_StatusEffect
Power of Protection : lI7vVf8g : ShieldTotemExplainer_StatusEffect
Debug : 0lnyKHnJ : Stamper_Conviction_StatusEffect
Debug : e7hPKNHy : Stamper_StatusEffect
Training Mode : VaPByKew : Stamper_Transition_StatusEffect
Cynderpox : jealQHay : Raven_Cynderpox_StatusEffect
Debug : uYxoHgzT : Raven_FlyingManager_StatusEffect
Debug : HBmbDUP0 : Raven_Flying_StatusEffect
Debug : 8VxgPIhk : Raven_MushroomManager_StatusEffect
Inky Power : Mwpf0wze : Raven_Phase2Transition_Enrage_Effect_StatusEffect
Cursed Avian : lJK3vaMW : Raven_Phase2Transition_Enrage_Manager_StatusEffect
Cynder : 3OWTyINR : Raven_StatusEffect
Twilight Enzyme : A2Il19nu : Raven_Tangling_Buff_StatusEffect
Cleansing Seeds : qPbF8J0S : Raven_Tangling_CleanseToxin_StatusEffect
 : T5P7AYbV : Raven_Tangling_StatusEffect
Thornbark : 3W9rbxb9 : Raven_Thornbark_StatusEffect
Cynderpox : fhV6Eu69 : Raven_ThornSupportMage_StatusEffect
Thornbark Channeler : YH1HokPL : Raven_ThornSupportMage_ThornChannel_Helper_StatusEffect
Blighted Ink : QKhQMqem : ToxinGunk_Countdown_StatusEffectData
Can Be Near Death : 31xOSch4 : CanBeNearDeath_StatusEffect
Petrifying Gaze : 8bvd06Dv : Kraken_EyeBeam_CountdownManager_StatusEffect
Snare : t0aIGq67 : Kraken_EyeBeam_Countdown_Snare_StatusEffect
Leviathan : 6rWWxxQF : Kraken_StatusEffect
Leviathan : 1gB9yUTj : LinkHealth_StatusEffect
Reviving : 27Bvt9Th : Revivable_StatusEffect
Inky Exoskeleton : RVnRQr8A : Tentacle_DamageReduction_StatusEffect
Leviathan : O8yUoNtA : Tentacle_StatusEffect
 : 8YlFJh5B : Mimic_Counter_StatusEffect
Mimic Base Form : pA0gnxP0 : Mimic_IsStillBase_StatusEffect
Debug : 6TuFIYBv : Mimic_Manager_StatusEffect
Debug : 69G0AnFS : Mimic_T1_SlimpeSpawner_StatusEffect
Debug : PejzUKQv : Mimic_T2_SlimpeSpawner_StatusEffect
Debug : dKoTPLyY : Mimic_Transformed_Second_StatusEffect
Debug : Kywwm9IX : Mimic_Transform_First_StatusEffect
Debug : 3eMslruN : Mimic_Transform_MC_StatusEffect
Debug : eUXXrnQB : Mimic_Transform_MM_StatusEffect
Debug : sHx4aL86 : Mimic_Transform_Second_StatusEffect
Debug : aQ7huIkO : Mimic_Transform_WV_StatusEffect
Nim's Revenge : aqg20b4B : NimTheLost_Countdown_GainRage_StatusEffect
Debug : 4CYfaLnA : NimTheLost_Manager_StatusEffect
Nim the Lost : 49BqsJFW : NimTheLost_Passive_StatusEffect
Nim's Rage : 13Dl2tSw : NimTheLost_Rage_Attack_StatusEffect
Nim's Rage : mFKj8aah : NimTheLost_Rage_StatusEffect
Debug : CrQmmHPQ : QuadrupedDummy_Activated_StatusEffect
Activating : JmQEXozP : QuadrupedDummy_Activate_StatusEffect
Power Drain : XtgokRxs : QuadrupedDummy_Base_StatusEffect
Training Mode : rSaH8mo9 : QuadrupedDummy_Counterattack_PerPlayer_StatusEffect
Dormant : O5tm0TqM : QuadrupedDummy_Dormant_StatusEffect
Power Drain : XqOQh7LF : QuadrupedDummy_PowerDrain_StatusEffect
Powering Up : 2BHr7OVd : QuadrupedDummy_SelfPowerUp_StatusEffect
Blighted Ink : evKa4XY0 : Rhinferno_LavaPuddle_StatusEffectDamage_StatusEffectData
Raging Rhinferno : eAaR6R1S : Rhinferno_SecondPhase_StatusEffect
Debug : AXhzepsc : Rhinferno_SpawnBombbit_T1_StatusEffect
Debug : Ad4XkUmV : Rhinferno_SpawnBombbit_T2_StatusEffect
Debug : qnKVLCMG : Rhinferno_SpawnBombbit_T3_StatusEffect
 : JjFkvtam : Scavenger_EnrageBuff_StatusEffect
Volatile : 65D7JMDm : SuicideScavenger_PassiveDescription_StatusEffect
 : VW9NAWRR : Hand_KillSelfAtTurnEnd_StatusEffect
Worn Down : 7D900FyP : Hand_LoseAttack_StatusEffect
 : 1cOHsrmr : Hand_PunchOnly_StatusEffect
Cracked : dUPa25ls : RuhnstoneGuardian_Cracked_StatusEffect
Hand of Ruhnstone : LFjdAD6p : ShadowOfRuhnstone_Hand_StatusEffect
Shadow of Ruhnstone : BN4Cqx7q : ShadowOfRuhnstone_HeadP3_StatusEffect
Cracking : kPb8ImCK : ShadowOfRuhnstone_Head_Cracking_StatusEffect
Shadow of Ruhnstone : g12Jc470 : ShadowOfRuhnstone_Head_StatusEffect
Woozy : nxE2R2JL : ShadowOfRuhnstone_Head_StunnedProgress_StatusEffect
Knocked Out : C8olYD6a : ShadowOfRuhnstone_Head_StunnedTransition_StatusEffect
Knocked Out : 5zDhN9Bx : ShadowOfRuhnstone_Head_Stunned_StatusEffect
Inkbound Ruhnstone : Nnad46Tb : ShadowOfRuhnstone_RuhnstoneGuardian_Ranked13_StatusEffect
 : 0ztb9Whg : ShadowOfRuhnstone_RuhnstoneGuardian_StatusEffect
Alchemist : w31prKBo : Alchemist_SetDraft_StatusEffect
Ambusher : zgrS9nYF : Ambusher_SetDraft_StatusEffect
Ancient Wisdom : D2dAdMMQ : Ancient_SetDraft_StatusEffect
Bastion : bOhbHrC2 : Bastion_SetDraft_StatusEffect
Beads of Power : 07ypGjrD : Bead_SetDraft_StatusEffect
Magma Mastery : hYqfJFPS : C01_MagmaMiner_SetDraft_StatusEffect
Shuriken Mastery : XVRdxzsE : C02_Mosscloak_SetDraft_StatusEffect
Shardglobe Mastery : 5gJFpnlU : C03_Claivoyant_SetDraft_StatusEffect
Weave Mastery : qfJDmjuO : C04_Weaver_SetDraft_StatusEffect
Shield Mastery : cgvLvlg0 : C05_Obelisk_SetDraft_StatusEffect
Star Mastery : t7TH3prK : C06_StarCaptain_SetDraft_StatusEffect
Carved : VIlQLIAb : Carved_SetDraft_StatusEffect
Venomous : yFQ65HSK : Contaminated_SetDraft_StatusEffect
Curios : Pkb6lHDQ : Curios_SetDraft_StatusEffect
Enchanted : xSv08Dyh : Enchanted_SetDraft_StatusEffect
Expert Binder : zFWP993b : ExpertBinder_SetDraft_StatusEffect
Fabled : oSO8DCR9 : Fabled_SetDraft_StatusEffect
Everfrost : 5sgJUzrS : Frigid_SetDraft_StatusEffect
Frostshade : OPfqaVbr : Frostshade_SetDraft_StatusEffect
Halfcharms : LTexSYPI : Halfcharm_SetDraft_StatusEffect
Inventor : n5gE4PcD : Inventions_SetDraft_StatusEffect
Kwilling Hoarder : KbKJqr2c : KwillingHoarder_SetDraft_StatusEffect
Molten : jKmAEO8M : Molten_SetDraft_StatusEffect
Mythos : 3KdUGoWh : Mythos_SetDraft_StatusEffect
Old Friends : bq1S5W4J : OldFriends_SetDraft_StatusEffect
Orb Lord : L79U5lxH : Orblord_SetDraft_StatusEffect
Pincushion : rbz6BrBM : Pincushion_SetDraft_StatusEffect
Precision : o4KrOgcv : Precision_SetDraft_StatusEffect
Reaver : 02nRRGQS : Reaver_SetDraft_StatusEffect
Eviscerator : 2MMNNbMz : Sanguine_SetDraft_StatusEffect
Shadow : JNy2SQK6 : Shadow_SetDraft_StatusEffect
Shocking : tGAl0VEM : Shocking_SetDraft_StatusEffect
Starwalker : 5A09Wdh7 : Starwalker_SetDraft_StatusEffect
Striker : RcQLBGIp : Striker_SetDraft_StatusEffect
Treasure Hunter : 497g9RT5 : Swashbuckler_SetDraft_StatusEffect
Swift : y5c6b3IM : Swift_SetDraft_StatusEffect
Tainted Heart : YJ24AAzA : TaintedHeart_SetDraft_StatusEffect
Stormking : 6pyGIBGx : Thunderlord_SetDraft_StatusEffect
Verdant : ohHNqYbb : Verdant_SetDraft_StatusEffect
Vigorous : nlTyOTnU : Vigorous_SetDraft_StatusEffect
Warden : xOlkj0GO : Warden_SetDraft_StatusEffect
Will Collector : sdCPezxN : WillCollector_SetDraft_StatusEffect
Heater Bonk : zXeJM4x8 : BonkUpgrade_AddHeat_StatusEffect
 : kbSwMl6a : BonkUpgrade_ManaGenerating_StatusEffect
Debug : dmOeJHVF : Flurry_Shuriken_Decrementer_StatusEffect
Debug : z9euNyp3 : HuntersDash_ShurikenSelf_Gate_StatusEffect
Quickening Dash : s6L0FWEU : HuntersDash_StatusEffect
Quickening Dash : MawMhWQJ : Throw_StatusEffect
Extended Pulse : 6orMJzNd : PsychicPulse_StatusEffect
Full Charge : 6agvFJay : FullCharge_StatusEffect
Psionic Charge : At4Dhmxs : PsionicCharge_StatusEffect
Debug : EzFb6AMW : Constrict_Fake_StatusEffect
Debug : pXo5EDVl : Constrict_StatusEffect
Debug : 1vl3oysA : Stitch_AOE_StatusEffect
Debug : ztBhYdIV : Stitch_DamageCounter_StatusEffect
Debug : sYDvHyCP : Stitch_PullAOE_StatusEffect
Detached Threads : nlEnhr0U : DetachedThread_StatusEffect
Thread Count : w73ad13G : ThreadAbilityDamage_StatusEffect
Debug : opxwBcBW : ThreadCount_Hidden_StatusEffect
Thread Count : 19uE4V9p : ThreadCount_StatusEffect
Threaded : 2rURTBRv : Threaded_StatusEffect
Debug : SS8gJcAj : ThreadRemove_StatusEffect
Bolstered Shield Bash : csk1AddD : ShieldBash_StatusEffect
 : 2sM3wIUW : Cryostasis_NegateSecondaryHit_StatusEffect
Debug : X706m2wG : MissionLeader_BuffManager_StatusEffect
Defensive Mode : y1aDvYp5 : MissionLeader_DefensiveModeAura_StatusEffect
Defensive Mode : XqvItWko : MissionLeader_DefensiveModeTrigger_StatusEffect
Omni Damage Boost : ElIzVqkJ : MissionLeader_OffensiveModeAura_StatusEffect
Offensive Mode : smh59WSR : MissionLeader_OffensiveModeTrigger_StatusEffect
 : S0aIsqf3 : RunicStrike_MagicalTrigger_StatusEffect
 : 6IjA5xYN : RunicStrike_PhysicalTrigger_StatusEffect
 : MtwhlgnL : Impale_PrimaryTargetMarker_StatusEffect
Critical Beacon : tTB9FcM3 : BeaconUpgrade_Common_CritChance_Aura_StatusEffect
Critical Beacon : TqmnwJFA : BeaconUpgrade_Common_CritChance_StatusEffect
Swift Beacon : KU9VPbrA : BeaconUpgrade_Common_Swift_StatusEffect
Shielding Beacon : 4jfO17Do : BeaconUpgrade_Epic_Evasive_Aura_StatusEffect
Evasive Beacon : gUaNX54r : BeaconUpgrade_Epic_Evasive_StatusEffect
Resistant Beacon : 29XUkwrC : BeaconUpgrade_Epic_Resistant_StatusEffect
Alacrity Engine : FADtnhYV : Beacon_Legendary_AlacrityEngine_Aura_StatusEffect
Alacrity Engine : 9YDa8o7A : Beacon_Legendary_AlacrityEngine_StatusEffect
Everglow Actuator : vDjVs47W : Beacon_Legendary_Everglow_APBoost_StatusEffect
Beacon : GJJ6R94Q : Beacon_Legendary_Everglow_Spawned_StatusEffect
Alacrity Engine : zYh9Od6F : Beacon_Legendary_Everglow_StatusEffect
Vulnerability Field : RSnbPM1l : Beacon_Legendary_VulnerabilityFIeld_StatusEffect
Magical Beacon : U0PN5FHz : BeaconUpgrade_Rare_Magical_Aura_StatusEffect
Magical Beacon : FxJnR0jp : BeaconUpgrade_Rare_Magical_StatusEffect
Physical Beacon : JTSvE0Q5 : BeaconUpgrade_Rare_Physical_Aura_StatusEffect
Physical Beacon : 3fTzcS8H : BeaconUpgrade_Rare_Physical_StatusEffect
Restorative Beacon : qbywEVAX : BeaconUpgrade_Uncommon_Heal_Aura_StatusEffect
Restorative Beacon : XWB2QGTg : BeaconUpgrade_Uncommon_Heal_StatusEffect
Shielding Beacon : YJAOB3aq : BeaconUpgrade_Uncommon_Shield_Aura_StatusEffect
Shielding Beacon : 4SdPyIwS : BeaconUpgrade_Uncommon_Shield_StatusEffect
Blurring Blink : 0CIMKESo : BlinkUpgrade_Epic_Evasive_StatusEffect
Extracting Blink : 2ynNQY1W : BlinkUpgrade_Epic_ManaOrb_StatusEffect
Discounting Blink : EfKe0KbY : BlinkUpgrade_Epic_RandomMana_StatusEffect
Quickening Blink : nkpyLSXq : BlinkUpgrade_Legendary_FlashStatBoost_StatusEffect
Quickening Blink : 8pJJRSQJ : BlinkUpgrade_Legendary_Flash_StatusEffect
Immovable : hflbfnCK : BlinkUpgrade_Legendary_Warp_ProcSetup_StatusEffect
Quickening Blink : OcmfkXgv : BlinkUpgrade_Rare_Cooldowns_StatusEffect
Marking Blink : 5xJD85Ow : BlinkUpgrade_Rare_Marked_StatusEffect
Shielding Blink : ROt5Ln2H : BlinkUpgrade_Rare_Shield_StatusEffect
Quickened Blink : D7Duvh5K : BlinkUpgrade_Uncommon_Cooldown_StatusEffect
Swift Blink : ey7UEzHX : BlinkUpgrade_Uncommon_Move_StatusEffect
Distant Blink : L1hBjmKp : BlinkUpgrade_Uncommon_Range_StatusEffect
Lethal Lightning : RHPUWkRI : ChainLightning_Epic_Crit_StatusEffect
Discounted Lightning : GsSHSaT9 : ChainLightning_Epic_Mana_StatusEffect
Smiting Lightning : l4RbaM6t : ChainLightning_Epic_Smite_StatusEffect
Empowering Lightning : p3qHLcaV : ChainLightning_Legendary_Bolt_StatusEffect
Debug : raKlFRWx : LightningSpear_Manager_StatusEffect
Debug : KewKh8G9 : LightningSpear_StatusEffect
High-Voltage Lightning : 1yAr8tkW : ChainLightning_Rare_Damage2_StatusEffect
Hexing Lightning : 82lxXIT2 : ChainLightning_Rare_Hex_StatusEffect
Charged Lightning : k8DB30dv : ChainLightning_Rare_Shocked_StatusEffect
Quickened Lightning : 9VVftL5J : ChainLightning_Uncommon_Cooldown_StatusEffect
Empowering Lightning : y4wr5AYk : ChainLightning_Uncommon_DamagePer_StatBoost_StatusEffect
Empowering Lightning : PpvrKuLo : ChainLightning_Uncommon_DamagePer_StatusEffect
Galvanizing Lightning : Q4XSwHsr : ChainLightning_Uncommon_ShockedOnCrit_StatusEffect
Rending Cleave : 6KOK8f1s : CleaveUpgrade_Epic_BleedDamage_StatusEffect
Bloodthirsty Cleave : nWY0dUe0 : CleaveUpgrade_Epic_Heal_StatusEffect
Discounted Cleave : z9gxEkHj : CleaveUpgrade_Epic_Mana_StatusEffect
Debug : noGOdhdW : CleaveUpgrade_Legendary_Hemorrhage_StatBoost_StatusEffect
Tempered Swing : qkub02DP : CleaveUpgrade_Legendary_Hemorrhage_StatusEffect
Razor-Sharp Cleave : am7Tpg9G : CleaveUpgrade_Rare_Bleed5_StatusEffect
Bolstered Cleave : AsefYH0Q : CleaveUpgrade_Rare_Damage_StatusEffect
Breaking Cleave : yFuT2G1w : CleaveUpgrade_Rare_Shattered_StatusEffect
Sharp Cleave : LT9tKDoX : CleaveUpgrade_Uncommon_Bleed2_StatusEffect
Quickened Cleave : AIBpc308 : CleaveUpgrade_Uncommon_CD_StatusEffect
Shielding Cleave : xs2D4sFc : CleaveUpgrade_Uncommon_Shield_StatusEffect
Rending Frost : 9fyurHud : ConeOfFrostUpgrade_Epic_DamageToFrost_StatusEffect
Glacial Frost : zhT1LWv2 : ConeOfFrostUpgrade_Epic_Frostbite_StatusEffect
Freezing Frost : PEUqGNrb : ConeOfFrostUpgrade_Epic_FrostDamage_StatusEffect
Mighty Frost : v3gR3otp : ConeOfFrostUpgrade_Rare_Damage_StatusEffect
Prepared Frost : 8862QSPH : ConeOfFrostUpgrade_Rare_FreeFirst_StatusEffect
Hexing Frost : 6fm0VfA7 : ConeOfFrostUpgrade_Rare_Hex_StatusEffect
Quickened Frost : tjwoP6TI : ConeOfFrostUpgrade_Uncommon_Cooldown_StatusEffect
Frigid Frost : 9TR360TX : ConeOfFrostUpgrade_Uncommon_Frostbite_StatusEffect
Wider Frost : egWco3Sq : ConeOfFrostUpgrade_Uncommon_Targetting_StatusEffect
Cultivated Potency : vX0qap5P : CultivateUpgrade_Epic_MagicalMana_StatusEffect
Cultivated Will : PBkmdMGj : CultivateUpgrade_Epic_Mana_StatusEffect
Cultivated Strength : oB7dFcwj : CultivateUpgrade_Epic_PhysicalMana_StatusEffect
Cultivated Will : CLchoCHB : CultivateUpgrade_Legendary_CropHarvest_StatusEffect
Cultivated Will : t3vDPXQV : CultivateUpgrade_Legendary_FlowerBloom_StatusEffect
Mushroom Growth : dHQ7tTkx : CultivateUpgrade_Legendary_MushroomGrowth_StatBoost_StatusEffect
Cultivated Will : hMTLIcbA : CultivateUpgrade_Legendary_MushroomGrowth_StatusEffect
Quickened Cultivation : VjWdCUI0 : CultivateUpgrade_Rare_CD_StatusEffect
Critical Cultivation : YTE5sAVK : CultivateUpgrade_Rare_Crit_StatusEffect
Cultivated Quickness : xRg3RjzP : CultivateUpgrade_Rare_Evasive_StatusEffect
Cultivated Vitality : vTXYd4IY : CultivateUpgrade_Uncommon_Heal_StatusEffect
Cultivated Swiftness : s28aaUIu : CultivateUpgrade_Uncommon_Movement_StatusEffect
Cultivated Shields : asW2yzP5 : CultivateUpgrade_Uncommon_Shield_StatusEffect
Blazing Incendiary : NNepOQzE : FireGrenade_Epic_Burn5_StatusEffect
Fueling Incendiary : knTBFT4v : FireGrenade_Epic_BurnDamageTo_StatusEffect
Combusting Incendiary : c9t1Bm5V : FireGrenade_Epic_BurnDamage_StatusEffect
Debug : dSnXL8fk : Wildfire_BurnAmountTracker_StatusEffect
Wildfire : MHTgG889 : Wildfire_StatusEffect
Smouldering Incendiary : wpENUA6b : FireGrenade_Rare_Damage_StatusEffect
Fire Starter Incendiary : 8Tn6czk1 : FireGrenade_Rare_FireStarter_StatusEffect
Prepared Incendiary : f96tVm25 : FireGrenade_Rare_FreeFirst_StatusEffect
Scorching Incendiary : ozvXDyW5 : FireGrenade_Uncommon_Burn_StatusEffect
Quickened Incendiary : t9o14X2O : FireGrenade_Uncommon_Cooldown_StatusEffect
Explosive Incendiary : CBE18hcg : FireGrenade_Uncommon_Crit_StatusEffect
Discounting Invigorate : anOj763r : Invigorate_Epic_ManaRandom_StatusEffect
Hastening Invigorate : zdE67khc : Invigorate_Epic_ReduceCD_StatusEffect
Resistant Invigorate : MQ0lLagQ : Invigorate_Epic_Resistant_StatusEffect
Adrenaline : zmvEB7DK : AdrenalineRush_StatusEffect
Battle Cry : VXjBy5Tl : Battlecry_WasHit_StatusEffect
Call To Arms : c1t5dOYu : CallToArms_StatusEffect
Call To Arms : 4kHfVnA4 : Invigorate_Legendary_AdrenalineRushManager_StatusEffect
Adrenaline Rush : K7GkEqKK : Invigorate_Legendary_AdrenalineRush_StatusEffect
Call To Arms : UxbFQLwY : Invigorate_Legendary_BattleCryManager_StatusEffect
Call To Arms : yJswKlCc : Invigorate_Legendary_CallToArmsManager_StatusEffect
Call To Arms : zBaYgRj1 : Invigorate_Legendary_CallToArms_StatusEffect
Battle Cry : hV32WArx : Wrath_AP_StatusEffect
Battle Cry : FvaCboDl : Wrath_StatusEffect
Bolstered Invigorate : oGfQ1f1Q : Invigorate_Rare_AP_StatusEffect
Critical Invigoration : M6nYcEJl : Invigorate_Rare_Crit_StatusEffect
Restorative Invigorate : bxjqoJB8 : Invigorate_Rare_Heal_StatusEffect
Quickening Invigorate : kVHBmB8c : Invigorate_Uncommon_CDRandom_StatusEffect
Quickened Invigorate : oJxVOWPr : Invigorate_Uncommon_CD_StatusEffect
Swiftening Invigorate : o26qPAEb : Invigorate_Uncommon_Movement_StatusEffect
Dreadful Jinx : sCFaBR2q : JinxUpgrade_Epic_DamagePer_StatusEffect
Lethal Jinx : kRF3E4YG : JinxUpgrade_Epic_Damage_StatusEffect
Discounted Jinx : 2Kx3kNAO : JinxUpgrade_Epic_Mana_StatusEffect
Critical Jinx : Gtxsvb55 : JinxUpgrade_Legendary_Bewitch_StatusEffect
Critical Jinx : WUrRs3Bm : JinxUpgrade_Legendary_Consume3_StatusEffect
Critical Jinx : uBcnzA9T : JinxUpgrade_Legendary_Vortex_StatusEffect
Critical Jinx : 7EBhkWh0 : JinxUpgrade_Rare_CritChance_StatusEffect
Dreaded Jinx : nEd6jdhG : JinxUpgrade_Rare_Dread_StatusEffect
Preserving Jinx : 4OtekMt1 : JinxUpgrade_Rare_ManaMagical_StatusEffect
Quickened Jinx : 4OhRllQJ : JinxUpgrade_Uncommon_CD_StatusEffect
Dire Jinx : nBTz8SUM : JinxUpgrade_Uncommon_DamagePer_StatusEffect
Potent Jinx : wCg03TxK : JinxUpgrade_Uncommon_Damage_StatusEffect
Mirror Image : IyIKLPqz : MirrorImageUpgrade_Epic_AP_StatusEffect
Discounting Image : rkI30cEy : MirrorImageUpgrade_Epic_ManaRandom_StatusEffect
Discounted Image : AtWIz116 : MirrorImageUpgrade_Epic_Mana_StatusEffect
Refraction : kCS4HqYG : MirrorImageUpgrade_Legendary_Refraction_StatusEffect
Accurate Image : BqzrzbLQ : MirrorImageUpgrade_Rare_Accurate_StatusEffect
Blurring Image : q2xAhGXh : MirrorImageUpgrade_Rare_Evasive_StatusEffect
Quickening Image : cpb7ckXy : MirrorImageUpgrade_Rare_RandomCD_StatusEffect
Quickened Image : oCEuyz0T : MirrorImageUpgrade_Uncommon_Cooldown_StatusEffect
Swift Image : dvvIxKSF : MirrorImageUpgrade_Uncommon_Movement_StatusEffect
Precise Image : UBl1wURG : MirrorImageUpgrade_Uncommon_Precise_StatusEffect
Large Pockets : 2XvzrL6X : PilferUpgrade_Epic_MoreKwillings_StatusEffect
Orb Thief : w7AXFbhs : PilferUpgrade_Epic_Orb_StatusEffect
Lucky Pilfer : r7mtXhvk : PilferUpgrade_Epic_Vestige_ProcNotifier_StatusEffect
Lucky Pilfer : SI1cK9vl : PilferUpgrade_Epic_Vestige_StatusEffect
Orb Thief : NncvUCHD : Heist_IsGuardian_StatusEffect
Orb Thief : JQhncbHL : Heist_Manager_StatusEffect
Orb Thief : O9o5ISQw : Heist_NimTheLost_StatusEffect
Heist : ubKp8hC5 : Heist_OncePerCombat_StatusEffect
Orb Thief : mWKIaqKT : IsVillain_StatusEffect
Quickened Pilfer : 4sqzERU7 : PilferUpgrade_Legendary_Mug_StatusEffect
Greedy Pilfer : 9zBnUr2H : PilferUpgrade_Rare_FreeFist_StatBoost_StatusEffect
Prepared Pilfer : RAr0T9of : PilferUpgrade_Rare_FreeFist_StatusEffect
Marking Pilfer : 5dtH7fQt : PilferUpgrade_Rare_Marked_StatusEffect
Greedy Pilfer : fOkFewjz : PilferUpgrade_Rare_Range_StatBoost2_StatusEffect
Greedy Pilfer : pb3occgG : PilferUpgrade_Rare_Range_StatBoost_StatusEffect
Greedy Pilfer : 8No3KYKX : PilferUpgrade_Rare_Range_StatusEffect
Quickened Pilfer : Wj2XHMkg : PilferUpgrade_Uncommon_CD_StatusEffect
Absorbing Pilfer : c0Sktujt : PilferUpgrade_Uncommon_HP_StatusEffect
Pickpocket Pilfer : mPSPGcY0 : PilferUpgrade_Uncommon_Swift_StatusEffect
Debilitating Poison : aE0KYVnJ : PoisonCloudUpgrade_Epic_PoisonDamageTo_StatusEffect
Putrid Poison : YMl5TWSk : PoisonCloudUpgrade_Epic_PoisonDamage_StatusEffect
Mighty Vapor : cd7egDzo : PoisonCloudUpgrade_Epic_Poison_StatusEffect
Debug 2 : X5yNBtAX : Toxic_PoisonAmountTracker_StatusEffect
Toxic : 7SxF4zjd : Toxic_StatusEffect
Critical Vapor : 9CI3Y92h : PoisonCloudUpgrade_Rare_Crit_StatusEffect
Noxious Vapor : Wwj5mDSy : PoisonCloudUpgrade_Rare_Damage_StatusEffect
Prepared Vapor : qxXDojCh : PoisonCloudUpgrade_Rare_FreeFirst_StatusEffect
Quickened Vapor : gcl3V0mX : PoisonCloudUpgrade_Uncommon_Cooldown_StatusEffect
Potent Vapor : yU4bUH9E : PoisonCloudUpgrade_Uncommon_Poison_StatusEffect
Widespread Vapor : 7epfmTN3 : PoisonCloudUpgrade_Uncommon_Targetting_StatusEffect
Critical Grasp : RjHyccdt : PullUpgrade_Epic_Crit_StatusEffect
Violent Grasp : pEuUoLr1 : PullUpgrade_Epic_Damage_StatusEffect
Extracting Grasp : NhBKLoPE : PullUpgrade_Epic_Orb_StatusEffect
 : IHG8l7sC : PullUpgrade_Epic_Orb_TurnCount_StatusEffect
Quickened Grasp : YJjlyXjY : PullUpgrade_Envelop_AbilityData_StatusEffect
Dazing Grasp : JHyO1nAc : PullUpgrade_Rare_Dazed_StatusEffect
Prepared Grasp : yBz2LjHd : PullUpgrade_Rare_FreeFirst_StatusEffect
Marking Grasp : xO78PjJl : PullUpgrade_Rare_Marked_StatusEffect
Quickened Grasp : dkmHMlLY : PullUpgrade_Uncommon_CD_StatusEffect
Distant Grasp : kFGsGNw0 : PullUpgrade_Uncommon_Range_StatusEffect
Sapping Grasp : 69krIav2 : PullUpgrade_Uncommon_Sap_StatusEffect
Blurring Quicken : JCueCjM5 : Quicken_Epic_Evasive_StatusEffect
Prepared Quicken : OztD5OwM : Quicken_Epic_FreeFirst_StatusEffect
Enhanced Quicken : Pb0TMmyJ : Quicken_Epic_RandomCD_StatusEffect
Accelerate : TJXccA0y : Quicken_Legendary_Accelerate_StatusEffect
Quickened Quicken : f7YjLvCA : Quicken_Rare_CD_StatusEffect
Magic Quicken : JYC7jqWA : Quicken_Rare_MagicalCD_StatusEffect
Physical Quicken : E2jbLedm : Quicken_Rare_PhysicalCD_StatusEffect
Invigorating Quicken : mP5I9XB0 : Quicken_Uncommon_AP_StatusEffect
Swiftened Quicken : eDoatrEn : Quicken_Uncommon_Endurance_StatusEffect
Vigorous Quicken : 56CxkeX9 : Quicken_Uncommon_Vigor_StatusEffect
Amplified Restoration : h4bVGsKh : RestorationUpgrade_Epic_Heal5_StatusEffect
 : kjRlAdFL : RestorationUpgrade_Epic_MaxHP_Setup_StatusEffect
 : Vspwjoyo : RestorationUpgrade_Epic_MaxHP_StatBoost_StatusEffect
Nurturing Restoration : KJW7KgkR : RestorationUpgrade_Epic_MaxHP_StatusEffect
Resistant Restoration : FXDTgH5Q : RestorationUpgrade_Epic_Resistant_StatusEffect
Regeneration : oR6Hp7at : Restoration_Legendary_Mend_StatusEffect
Regeneration : oSKsWSU0 : Restoration_Legendary_Regeneration_StatusEffect
Prepared Restoration : fGDmgOhP : RestorationUpgrade_Rare_FreeFirst_StatusEffect
Mending Restoration : NSonUh91 : RestorationUpgrade_Rare_HealIfHalfHP_StatusEffect
Sturdy Restoration : fLJ2cmyc : RestorationUpgrade_Rare_Overheal_StatusEffect
Rushed Restoration : K6KFSakr : RestorationUpgrade_Uncommon_CDHeal_StatusEffect
Quickened Restoration : rW5EGKMo : RestorationUpgrade_Uncommon_CD_StatusEffect
Shielding Restoration : V9CjO503 : RestorationUpgrade_Uncommon_Shield_StatusEffect
Fortifying Wall : txbN8U1H : ShieldWallUpgrade_Epic_CDOnHealth_StatusEffect
Impenetrable Wall : lB60PI0u : ShieldWallUpgrade_Epic_SelfShield_StatusEffect
Fortified Wall : hdE54g86 : ShieldWallUpgrade_Epic_ShieldPerMove_StatusEffect
Barbed Wall : 9C1ooA2n : ShieldWallUpgrade_Legendary_SpikedWall_StatusEffect
Restorative Wall : E2xgtRH8 : ShieldWallUpgrade_Rare_Heal_StatusEffect
Thickened Wall : sbSx7fr4 : ShieldWallUpgrade_Rare_ShieldPerDR_StatusEffect
Spiked Wall : FGDvXlIq : ShieldWallUpgrade_Rare_Spiked_StatusEffect
Quickened Wall : qA8LzIzx : ShieldWallUpgrade_Uncommon_Cooldown_StatusEffect
Plated Wall : n7ISsLDC : ShieldWallUpgrade_Uncommon_SelfShield_StatusEffect
Stockpiled Wall : 2OvMWl1Q : ShieldWallUpgrade_Uncommon_ShieldTurn_StatBoost_StatusEffect
Stockpiled Wall : hzlHqMy5 : ShieldWallUpgrade_Uncommon_ShieldTurn_StatusEffect
Debug : cfh3wJ0s : ShieldWallUpgrade_Uncommon_ShieldTurn_UseTracker_StatusEffect
Critical Smoke Bomb : vxM8NlTp : SmokeBomb_Epic_Crit_StatusEffect
Devastating Smoke Bomb : lL9j01nm : SmokeBomb_Epic_Damage_StatusEffect
Widespread Smoke Bomb : 7PsOuC77 : SmokeBomb_Epic_Range_StatusEffect
Cluster Bomb : 6NEMENzC : SmokeBomb_Legendary_ClusterBomb_Check_StatusEffect
Quickened Smoke Bomb : Gv2rOWLF : SmokeBomb_Legendary_ClusterBomb_DidTrigger_StatusEffect
Quickened Smoke Bomb : gRcodWM6 : SmokeBomb_Legendary_ClusterBomb_IsHit_StatusEffect
Quickened Smoke Bomb : GGY2N5T0 : SmokeBomb_Legendary_ClusterBomb_StatusEffect
Debug : SYcNlbeb : SmokeBomb_Rare_FreeFirst_StatBoost_StatusEffect
Prepared Smoke Bomb : O7oHkQ4u : SmokeBomb_Rare_FreeFirst_StatusEffect
Hexing Smoke Bomb : 9X6qxFKc : SmokeBomb_Rare_Hex_StatusEffect
Shattering Smoke Bomb : JHcVFBmH : SmokeBomb_Rare_Shatter_StatusEffect
Shrapnel Smoke Bomb : T8nKwplw : SmokeBomb_Uncommon_Bleed_StatusEffect
Quickened Smoke Bomb : uFPqSM2w : SmokeBomb_Uncommon_CD_StatusEffect
Potent Smoke Bomb : dH9pqpEk : SmokeBomb_Uncommon_Damage_StatusEffect
Essence Mutation : GqPBQWgy : Symbiote_Common_Essence_StatusEffect
Somatic Mutation : cSKNr8IX : Symbiote_Common_Somatic_StatusEffect
Essence Symbiote : jsSCS5E9 : Symbiote_Epic_Essence_StatusEffect
Somatic Symbiote : QNfAjKCE : Symbiote_Epic_Somatic_StatusEffect
Debug : 46fT21AY : Symbiote_Legendary_Parasite_StatusEffect
Prepared Symbiote : Bmtx2TTU : Symbiote_Rare_FreeFirst_StatusEffect
Healing Symbiote : KpHKscaO : Symbiote_Rare_Heal_StatusEffect
Quickened Symbiote : GApCLrSj : Symbiote_Uncommon_CD_StatusEffect
Shielding Symbiote : N6ueN7or : Symbiote_Uncommon_Shield_StatusEffect
 : 0VBUYAJY : ClassStatus_GainGraceOnNoMove_ExtraGrace_StatusEffect
 : 4wL3zLKD : ClassStatus_GainGraceOnNoMove_StatusEffect
 : faOzLfdX : ClassStatus_MovementPerTurn_MovementCounter_StatusEffect
 : AtloJjeh : ClassStatus_MovementPerTurn_StatusEffect
 : 8nh0o3Fk : ClassStatus_DefaultBehaviorPerOrb_StatusEffect
 : dwkAj82s : ClassStatus_ManaPerTurn_StatusEffect
 : argDO8Hf : ClassStatus_ShieldPerTurn_StatusEffect
 : J7yhAUn4 : ClassStatus_DodgeChanceToDodge_StatusEffect
 : nmzkexbp : ClassStatus_SpawnOrbOnTurnStart_StatusEffect
 : fEXC3L4s : C01_ClassPassive_DamageTakenLastTurn_StatusEffect
 : BCWPOCUw : C01_ClassPassive_HeatAdderHelper_StatusEffect
 : LSWFHYye : C01_ClassPassive_HeatRemoverHelper_StatusEffect
Heat : sShLlTrb : C01_ClassPassive_Heat_StatusEffect
 : lsWuFOyJ : C01_ClassPassive_Heat_VFX_StatusEffect
Heat : pJnEq97m : C01_ClassPassive_StatusEffect
Shuriken : n2jH3cY7 : C02_Shuriken_Counter_StatusEffect
Shuriken : 3prKubc3 : C02_Shuriken_StatusEffect
Power Aura : JvfmE6bn : C03_BigBuff_Aura_StatusEffect
Power Aura : U39tMA4m : C03_BigBuff_StatusEffect
Psionic Charge : IqWAFr5C : C03_Clairvoyant_StatusEffect
Hazard Aura : vyyYB52t : C03_HazardAura_Aura_StatusEffect
Hazard Aura : cJM90Vlo : C03_HazardAura_StatusEffect
 : 9l6qrOgy : C04_Elemental_StatusEffect
Controlled Weaving : xobdKsOz : C04_ThreadSpinnerStatBoost_StatusEffect
Thread Count : fvlmBzVu : C04_ThreadSpinner_StatusEffect
Crush : TGqSMgOn : C05_Guardian_StatusEffect
Crush : MdQNgazl : C05_Momentum_StatusEffect
Drone Commander : Sw9bdk1b : C07_SentinelDrone_Passive
Sentinel Drone : HEzE3tkp : C07_SentinelDrone_Preview_StatusEffect
Sentinel Drone : sdNKQHnl : C07_SentinelDrone_StatusEffect
Martial Master : YeEzG1es : C08_ComboBuilder_StatusEffect
Martial Master : I74cpU5C : C08_Combo_Manager_StatusEffect
Combo : hmF59DR5 : C08_Combo_StatusEffect
Runic Mastery : EdLEFzkD : C08_RunicMastery_Passive
Godkeeper : Den9JKYE : C09_Empyrean_Passive_StatusEffect
Velocity : gHWlukv0 : C09_Empyrean_Passive_Velocity_StatusEffect
Precise : bftGKDvz : Precise_StatusEffect
Omni Power Surge : pEcHyCxf : AbilityPowerBuff_Binding_StatusEffect
Omni Power Enhancement : 9j7OxsIq : AbilityPowerBuff_Combat_StatusEffect
Omni Damage Boost : mvu3I2u2 : AbilityPowerBuff_Turn_StatusEffect
Magical Power Surge : FRg4Tjde : MagicalBuff_Binding_StatusEffect
Magical Power Enhancement : yNlnXezD : MagicalBuff_Combat_StatusEffect
Magic Power Boost : vd15dQPe : MagicalBuff_Turn_StatusEffect
Physical Power Surge : YJ7zWC2H : PhysicalBuff_Binding_StatusEffect
Physical Power Enhancement : qKTE5wR5 : PhysicalBuff_Combat_StatusEffect
Physical Power Boost : ngNsO7c3 : PhysicalBuff_Turn_StatusEffect
Brain Tuna : BK8vc9Pr : Fish_CostReductionPerTurn_StatusEffect
Oozing Jelly : JbhVDjWv : Fish_CritChanceAndPoison_StatusEffect
Lucky Horseshoe Crab : SQ0eM13v : Fish_DodgeGainCrit_Crit_StatusEffect
Lucky Horseshoe Crab : xD57seR1 : Fish_DodgeGainCrit_Dodge_StatusEffect
Crimson Kwillfish : vuPbLmE9 : Fish_ExtraDamage_StatusEffect
Prickly Puffer : lTJtKOVj : Fish_HexShatterOnBeingHit_StatusEffect
Bluespined Cod : fSe4ONtK : Fish_ManaPool_StatusEffect
Helmet Crab : a7VbpJhh : Fish_ShieldPerTurn_Shielding_StatusEffect
 : uTLzgyCY : Potion_Common_Shield_StatusEffect
Elemental Ale : kOS0xt1Y : Potion_Epic_FrostbiteBurn_StatusEffect
Bloodthirst Blend : SoxTddVE : Potion_Epic_HealOnBeingHit_StatusEffect
Debug : cX3BuLa6 : Potion_Epic_Smite_StatusEffect
Genie's Blessing : YsYNFzJy : Potion_Legendary_Genie_8_MaxHPMovement_StatusEffect
Debug : lvsDTeKT : Potion_Legendary_Genie_StatusEffect
Debug : EMycL1AJ : Potion_Rare_Evasive_StatusEffect
Unstable Brew : FVPTLy63 : Potion_Rare_PowerIntoDamageReduction_DamageReduction_StatusEffect
Unstable Brew : 1nfqjsqH : Potion_Rare_PowerIntoDamageReduction_StatusEffect
Potion of Power : h36I4Ep9 : Potion_Uncommon_Power_StatusEffect
Soulshackle : dJ0drDeT : Captor_Soulshackle_StatusEffect
Mimicked Mosscloak : 5pKFRRoB : Mimic_MC_2_StatusEffect
Mimicked Shuriken : mwcS3ekK : Mimic_MC_AttackCounter_StatusEffect
Mimicked Magma Miner : DaCGk2ly : Mimic_MC_Hidden_StatusEffect
Mimicked Shuriken : CRaUKCzt : Mimic_MC_Shuriken_StatusEffect
Mimicked Mosscloak : GAH5adDJ : Mimic_MC_StatusEffect
Mimicked Magma Miner : I5KdTz6A : Mimic_MM_2_StatusEffect
Mimicked Heat : UV71Ggbe : Mimic_MM_HeatMax_StatusEffect
Mimicked Heat : 9vTrdcBc : Mimic_MM_Heat_StatusEffect
Mimicked Magma Miner : Voo4gaLf : Mimic_MM_Hidden_StatusEffect
Mimicked Magma Miner : NqFIbfEw : Mimic_MM_StatusEffect
Mimicked Weaver : XGuVFuD3 : Mimic_WV_2_StatusEffect
Mimicked Magma Miner : vJHWkf0U : Mimic_WV_Hidden_StatusEffect
Mimicked Weaver : Mb3gOxRl : Mimic_WV_StatusEffect
Mimicked Threads : 56PKPAut : Mimic_WV_Thread_StatusEffect
Ponderer : gGoT3Kyk : OrblordAndExpertBinder_SetDraft_StatusEffect
Barbarian Champion : 4qc9p8LR : ReaverAndVigorous_SetDraft_StatusEffect
Tallest Tree : DomYwgwK : ThunderlordAndVerdant_SetDraft_StatusEffect
Debug : W8DGfE9H : BonkUpgrade_Epic_FreeFirst_StatBoost_StatusEffect
Prepared Bonk : JJ9neIgT : BonkUpgrade_Epic_FreeFirst_StatusEffect
Quickening Bonk : e26ehRuG : BonkUpgrade_Legendary_CD_StatusEffect
Shielding Bonk : Mv4lIx5V : BonkUpgrade_Rare_Shielding_StatusEffect
 : oK0rRWdJ : BonkUpgrade_Uncommon_CritDamage_StatusEffect
Bolstered Bonk : EvxrvS6c : BonkUpgrade_Uncommon_Damage_StatusEffect
Whopping Bonk : WIAjXa7c : BonkUpgrade_Epic_Damage_StatusEffect
Debug : eXr7pEvQ : BonkUpgrade_Epic_FreeBonks_StatBoost_StatusEffect
Whack-A-Bonk : ygyJqblz : BonkUpgrade_Epic_FreeBonks_StatusEffect
Extracting Bonk : bxMg0uwp : BonkUpgrade_Epic_SpawnOrb_StatusEffect
Debug : PHDDJmFP : BonkUpgrade_Legendary_Thwack_StatusEffect
Cracked : Q3sKM6E6 : Cracked_StatusEffect
Mined : KpepKTtn : Mined_StatusEffect
Scorching Bonk : eq2jaswp : BonkUpgrade_Rare_AddBurn_StatusEffect
Critical Bonk : kO3vmgY7 : BonkUpgrade_Rare_CritDamage_StatusEffect
Shattering Bonk : tSa3wGkX : BonkUpgrade_Rare_Shatter_StatusEffect
Smouldering Bonk : OazIx7Pt : BonkUpgrade_Uncommon_AddBurn_StatusEffect
Efficient Bonk : fQTVHvmC : BonkUpgrade_Uncommon_Movement_StatusEffect
Oversized Bonk : m1AauM71 : BonkUpgrade_Uncommon_Targetting_StatusEffect
Shattering Leap : EIND3EmH : LeapingStrikeUpgrade_AddIncomingDamage_StatusEffect
Heavy Leap : B6paaa5v : LeapingStrikeUpgrade_Common_Damage_StatusEffect
Shielding Strike : rG58xXlz : LeapingStrikeUpgrade_Shielding_StatusEffect
Quickening Strike : raBlt1Q5 : LeapingStrikeUpgrade_Uncommon_CDOnKill_StatusEffect
Critical Leap : bhdvLOuH : LeapingStrikeUpgrade_Epic_CritDamage_StatusEffect
Dense Leap : H9t1TqUr : LeapingStrikeUpgrade_Epic_Damage_StatusEffect
Discounted Leap : 6Rmx6bW5 : LeapingStrikeUpgrade_Epic_Mana_StatusEffect
Hot Entry : 12j0Udb3 : LeapingStrikeUpgrade_Legendary_Crater_StatusEffect
Excavated : c1ues3Tv : LeapingStrikeUpgrade_Legendary_Excavate_StatusEffect
Scorching Leap : 6Vc89H81 : LeapingStrikeUpgrade_Rare_Burn_StatusEffect
Shielding Leap : 9XYcWlbf : LeapingStrikeUpgrade_Rare_Shield_StatusEffect
Stunning Leap : 81Ftg8vv : LeapingStrikeUpgrade_Rare_Stun_StatusEffect
Quickened Leap : V8lB7JWx : LeapingStrikeUpgrade_Uncommon_CD_StatusEffect
Efficient Leap : El2qP5nx : LeapingStrikeUpgrade_Uncommon_Movement_StatusEffect
Bolstered Leap : pS2gxlRP : LeapingStrikeUpgrade_Uncommon_Targetting_StatusEffect
Critical Smash : WAmYDBSc : SmashUpgrade_CritChance_StatusEffect
Ultimate Smash : 33rH054e : SmashUpgrade_Legendary_DamagePerUse_StatBoost_StatusEffect
Ultimate Smash : weGY1np0 : SmashUpgrade_Legendary_DamagePerUse_StatusEffect
Quickened Smash : o2ToWSUy : SmashUpgrade_Rare_Shield_StatusEffect
 : MEVL7VCn : SmashUpgrade_ReduceCooldownOnKill_StatusEffect
 : jVEHm9KI : SmashUpgrade_Stun_StatusEffect
Breaking Smash : 5kEcdofL : SmashUpgrade_Uncommon_Broken_StatusEffect
Oversized Smash : WQI2SGGm : SmashUpgrade_Epic_AOEUpgrade_StatusEffect
Critical Smash : zbSx02ud : SmashUpgrade_Epic_CritDamage_StatusEffect
Discounted Smash : sv2jAdXr : SmashUpgrade_Epic_ReduceManaCost_StatusEffect
Demolish : 7NnVsEro : SmashUpgrade_Legendary_Demolish_StatusEffect
Detonate : MpKeGy1g : SmashUpgrade_Legendary_Detonate_StatusEffect
Debug : g2rqHArx : SmashUpgrade_Legendary_Tantrum_CD_StatusEffect
Demolish : eMz6hYk9 : SmashUpgrade_Legendary_Tantrum_StatusEffect
Quickened Smash : haxacMg0 : SmashUpgrade_Rare_CD_StatusEffect
Mega Smash : RXBlTbgD : SmashUpgrade_Rare_Damage_StatusEffect
Extracting Smash : NDagSjsT : SmashUpgrade_Rare_SpawnOrb_StatusEffect
Scorching Smash : 93nWs17u : SmashUpgrade_Uncommon_Burn_StatusEffect
Heatened Smash : NDN7tf0e : SmashUpgrade_Uncommon_Heat_StatusEffect
Wrecking Smash : lN2tlSom : SmashUpgrade_Uncommon_ShieldOnDefeat_StatusEffect
Critical Flurry : TkAQS2VY : FlurryUpgrade_Epic_CritDamage_StatusEffect
Destructive Flurry : sb6ILDwm : FlurryUpgrade_Epic_Damage_StatusEffect
Discounted Flurry : gDJmhQFz : FlurryUpgrade_Epic_Mana_StatusEffect
 : lUpBpf6J : FlurryAlt_HitMarked_StatusEffect
Quickened Incendiary : lEc19YWX : FlurryAlt_HitMarked_Trigger_StatusEffect
Debug : UQHoC6wa : FlurryAlt_Hitting_StatusEffect
Debug : qbvY760s : FlurryAlt_StatusEffect
Debug : ovdNA10F : FlurryUpgrade_Legendary_Barrage_Count_StatusEffect
Debug : bxPsmTqA : FlurryUpgrade_Legendary_LethalBurst_ShurikenHelper_StatusEffect
Debug : bBdrlpzd : FlurryUpgrade_Legendary_LethalBurst_StatusEffect
Debug : KJI53934 : FlurryUpgrade_Legendary_Outburst_StatusEffect
Lacerating Flurry : TSvbIAyg : FlurryUpgrade_Rare_Bleed_StatusEffect
Ravaging Flurry : o0y5MShg : FlurryUpgrade_Rare_Damage_StatusEffect
Poison Flurry : zYsQM3Bb : FlurryUpgrade_Rare_Poison_StatusEffect
Distant Flurry : SMkcocNc : FlurryUpgrade_Uncommon_Range_StatusEffect
Shielding Flurry : qM7SFem2 : FlurryUpgrade_Uncommon_Shield_StatusEffect
Stockpiled Flurry : 2cvNkOaK : FlurryUpgrade_Uncommon_ShurikenPerTurn_StatusEffect
Hunter's Dash : 0VhOwvOR : HuntersDashUpgrade_CDOnKill_StatusEffect
Precise Dash : ncx90TTC : HuntersDashUpgrade_Common_Precise_StatusEffect
Quickening Dash : Ld8E2v21 : HuntersDashUpgrade_RandomCD_StatusEffect
Hexing Dash : gH7fWOza : HuntersDashUpgrade_Rare_Doom_StatusEffect
Hexing Dash : cjUcrjeN : HuntersDashUpgrade_Uncommon_Hex_StatusEffect
Swift Dash : UAk85Iok : HuntersDashUpgrade_Uncommon_MovementBoost_StatusEffect
Swift Dash : QmnpRcj6 : HuntersDashUpgrade_Uncommon_Movement_StatusEffect
Toxic Dash : DoMnB2PW : HuntersDashUpgrade_Uncommon_Poisonous_StatusEffect
Critical Dash : VGJdqMvH : HuntersDashUpgrade_Epic_Crit_StatusEffect
Blurring Dash : 0hdE9F6Q : HuntersDashUpgrade_Epic_Dodge_StatusEffect
Poison Dash : WWCd50SD : HuntersDashUpgrade_Epic_Poison_StatusEffect
Enegizing Dash : nL6uo1OK : HuntersDashUpgrade_Legendary_Contaminate_VFX_StatusEffect
 : KzzsCmHe : HuntersDashUpgrade_Legendary_Dance_StatusEffect
Enegizing Dash : qOwlqhAv : HuntersDashUpgrade_Legendary_Dance_VFX_StatusEffect
Debug : ebpLhPKO : HuntersDashUpgrade_Legendary_Mana_OncePerTurn_StatusEffect
Enegizing Dash : U3UqMoyG : HuntersDashUpgrade_Legendary_Mana_StatusEffect
Enegizing Dash : Dua18sUC : HuntersDashUpgrade_Legendary_Mana_VFX_StatusEffect
Quick Dash : GtpMhcMH : HuntersDashUpgrade_Rare_FreeCDFirst_StatusEffect
Debug : m22tqLwn : HuntersDashUpgrade_Rare_FreeManaFirst_StatBoost_StatusEffect
Prepared Dash : dtBL298d : HuntersDashUpgrade_Rare_FreeManaFirst_StatusEffect
Hunter's Dash : zD4hb8ux : HuntersDashUpgrade_Rare_PhysicalBuffStatBoost_StatusEffect
Strengthening Dash : R2ITXg8f : HuntersDashUpgrade_Rare_PhysicalBuff_StatusEffect
Quickened Dash : aWvYQtX0 : HuntersDashUpgrade_Uncommon_CD_StatusEffect
Distant Dash : bTBGJVpc : HuntersDashUpgrade_Uncommon_Range_StatusEffect
Shielding Dash : eE1ACPLb : HuntersDashUpgrade_Uncommon_Shield_StatusEffect
Energizing Marks : 61cJF4Gy : ThrowUpgrade_Legendary_ManaMarked_Count_StatusEffect
Energizing Marks : vmVqMLkz : ThrowUpgrade_Legendary_ManaMarked_StatusEffect
Marking Throw : Ut6w6yIk : ThrowUpgrade_Rare_Marked_StatusEffect
Shielding Throw : cNEqxIgA : ThrowUpgrade_Uncommon_ShieldOnKill_StatusEffect
Critical Throw : GFQypE7v : ThrowUpgrade_Epic_CritDamage_StatusEffect
Piercing Throw : 26xkhBWT : ThrowUpgrade_Epic_Damage_StatusEffect
Spinning Throw : 23JS0e3l : ThrowUpgrade_Epic_Twice_StatusEffect
Debug : Q57YHJdu : ThrowUpgrade_Legendary_PoisonShot_Poison_StatusEffect
Debug : rstaTe5A : ThrowUpgrade_Legendary_RicochetCount_StatusEffect
Debug : L6xsMKHF : ThrowUpgrade_Legendary_Ricochet_IsHit_StatusEffect
Quickening Dash : mgJz2HeX : ThrowUpgrade_Legendary_Ricochet_StatusEffect
Debug : 19WEkmr4 : ThrowUpgrade_Legendary_ShapshootBase_StatusEffect
Debug : RooNne2D : ThrowUpgrade_Legendary_SharphootMax_StatusEffect
Quickening Dash : QuMx9KHF : ThrowUpgrade_Legendary_Sharpshoot_StatusEffect
Debug : jDM3xMlS : ThrowUpgrade_Rare_Bounce_PoisonShot_StatusEffect
Debug : suejqSTv : ThrowUpgrade_Rare_Bounce_Ricochet_StatusEffect
Debug : HqqMnNGr : ThrowUpgrade_Rare_Bounce_Sharpshoot_StatusEffect
Bouncing Throw : U7JTDxEu : ThrowUpgrade_Rare_Bounce_StatusEffect
Debug : 2KCs8q3o : ThrowUpgrade_Rare_Bounce_Throw_StatusEffect
Poison-Tipped Throw : a7GgnfCL : ThrowUpgrade_Rare_PoisonFirst_StatusEffect
Scavenging Throw : HX9B4suH : ThrowUpgrade_Rare_Shuriken_StatusEffect
Lacerating Throw : VAPhslY4 : ThrowUpgrade_Uncommon_Bleed_StatusEffect
Sharp Throw : uL6gv4Ip : ThrowUpgrade_Uncommon_Damage_StatusEffect
Poison Throw : StKY4NTE : ThrowUpgrade_Uncommon_Poison_StatusEffect
Marking Pulse : 8dbk5MJH : PsychicPulseUpgrade_Rare_Marked_StatusEffect
Discounted Pulse : RqTvq6fP : PsychicPulse_Rare_Mana_StatusEffect
Critical Pulse : Dmlmrjsu : PsychicPulseUpgrade_Epic_Crit_StatusEffect
Mighty Pulse : Oo8XBlCR : PsychicPulseUpgrade_Epic_Damage_StatusEffect
Charging Pulse : pJWLT5oY : PsychicPulseUpgrade_Epic_PsionicCharge_StatusEffect
Aura Surge : LJFys7Ln : C03_AuraSurge_StatusEffect
Sapping Aura : ASkvuTrc : C03_SappingAura_StatusEffect
Charging Pulse : JljmJcBQ : PsychicPulse_Legendary_SpiritSapper_StatusEffect
Damage Aura : U0eeRkVM : C03_DamageAura_Aura_StatusEffect
Damage Aura : VHrjJSRg : C03_DamageAura_StatusEffect
Grievous Pulse : RunGdTQd : PsychicPulseUpgrade_Rare_DamageAura_StatusEffect
Prepared Pulse : UyHrotfR : PsychicPulseUpgrade_Rare_FreeFirst_StatusEffect
Shielding Pulse : BOu506t1 : PsychicPulseUpgrade_Rare_Shield_StatusEffect
Empowering Pulse : veDjrC8v : PsychicPulseUpgrade_Uncommon_AP_StatusEffect
Potent Pulse : 6F3BA96T : PsychicPulseUpgrade_Uncommon_Damage_StatusEffect
Extended Pulse : QpkPkjrk : PsychicPulseUpgrade_Uncommon_Range_StatusEffect
Critical Spirit Bomb : nJfAgQMA : SpiritBomb_Epic_Crit_StatusEffect
Charged Spirit Bomb : s5NRBPJt : SpiritBomb_Epic_DamagePer_StatusEffect
Discounted Spirit Bomb : plCERzLb : SpiritBomb_Epic_Mana_StatusEffect
Debug : S0AmLCq4 : SpiritNova_AuraCount_StatusEffect
Debug : 4kjnbzH6 : SpiritNova_StatusEffect
Charging Spirit Bomb : I5MN6toP : SpiritBomb_Rare_DamageBuild_StatBoost_StatusEffect
Charging Spirit Bomb : 9lF9k8OS : SpiritBomb_Rare_DamageBuild_StatusEffect
Surging Spirit Bomb : pCWRvIGl : SpiritBomb_Rare_Damage_StatusEffect
Shielding Spirit Bomb : VTEkOL9A : SpiritBomb_Rare_Shield_StatusEffect
Quickened Spirit Bomb : pUT3RCKB : SpiritBomb_Uncommon_CD_StatusEffect
Debug : UE4yCvJ6 : SpiritBomb_Uncommon_PsionicChargeOnKill_Counter_StatusEffect
Psionic-Sapping Spirit Bomb : uDDb14hH : SpiritBomb_Uncommon_PsionicChargeOnKill_StatusEffect
Psionic Spirit Bomb : SWDEBeDt : SpiritBomb_Uncommon_PsionicCharge_StatusEffect
Heal Aura : UVrjMFKK : C03_HealAura_StatusEffect
Critical Telekinesis : aoqK36f2 : TelekinesisUpgrade_Epic_Crit_StatusEffect
Catapulting Telekinesis : k8can9u6 : TelekinesisUpgrade_Epic_Damage_StatusEffect
Healing Telekinesis : DaDPruUc : TelekinesisUpgrade_Epic_HealAura_StatusEffect
Aurakinesis : GCJUDcaJ : C03_Aurakinesis_StatusEffect
Charging Telekinesis : xMqhBJQl : Telekinesis_Legendary_Astrakinesis_StatusEffect
Will Aura : VJdnrofb : C03_WillAura_StatusEffect
Prepared Telekinesis : wXbxvCJd : TelekinesisUpgrade_Rare_FreeFirst_StatusEffect
Hexing Telekinesis : 527gEy22 : TelekinesisUpgrade_Rare_Hex_StatusEffect
Shielding Telekinesis : hEsfuk0l : TelekinesisUpgrade_Rare_ShieldAura_StatusEffect
Psionic Aura : nPVnubNw : C03_PsionicAura_StatusEffect
Shielding Aura : md99xLm5 : C03_ShieldingAura_StatusEffect
Amplified Telekinesis : sMWUXaIH : TelekinesisUpgrade_Uncommon_Damage_StatusEffect
Charging Telekinesis : wFnzu6KV : TelekinesisUpgrade_Uncommon_PsionicCharge_StatusEffect
Extended Telekinesis : VEoXMVEo : TelekinesisUpgrade_Uncommon_Range_StatusEffect
Constricting Knots : M6IcTBL3 : ConstrictUpgrade_Epic_DamagePerThread_StatusEffect
Tightened Constrict : 6BAG5QYw : ConstrictUpgrade_Epic_Damage_StatusEffect
Seamless Constrict : u05Jz4T8 : ConstrictUpgrade_Epic_Seamless_StatusEffect
Debug : KdVLom9K : ConstrictUpgrade_Legendary_Entwine_StatusEffect
Debug : uAQWALQG : ConstrictUpgrade_Legendary_RopeBurn_StatusEffect
Debug : yHhRdvb5 : ConstrictUpgrade_Legendary_Strangulate_StatusEffect
Prepared Constrict : LDkeLDW0 : ConstrictUpgrade_Rare_FreeFirst_StatusEffect
Defensive Constrict : gqLjm9NM : ConstrictUpgrade_Rare_Shield_StatusEffect
Threading Constrict : 0g4aHA4j : ConstrictUpgrade_Rare_Thread_StatusEffect
Rope Friction : Io5O1lOm : ConstrictUpgrade_Uncommon_Burn_StatusEffect
Critical Constrict : O42s5tH5 : ConstrictUpgrade_Uncommon_Crit_StatusEffect
Pulling Constrict : ao6FnC5N : ConstrictUpgrade_Uncommon_Pull_StatusEffect
Critical Stitch : QnIXRmxv : StitchUpgrade_Epic_Crit_StatusEffect
Cross Stitch : jFHcC4TY : StitchUpgrade_Epic_DamagePerThread_StatusEffect
Seamless Stitch : AjgBP0md : StitchUpgrade_Epic_Seamless_StatusEffect
Debug : jpkVgrKT : Stitch_Legendary_Sew_StatusEffect
Debug : Q71HXddm : Stitch_Legendary_Splice_StatusEffect
Potent Stitch : 46wONk7Q : StitchUpgrade_Rare_Damage_StatusEffect
Prepared Stitch : clDwbvx4 : StitchUpgrade_Rare_FreeFirst_StatusEffect
Patchwork Stitch : xmdQrw4P : StitchUpgrade_Rare_Shield_StatusEffect
Quickened Stitch : Io8HDnHf : StitchUpgrade_Uncommon_Cooldown_StatusEffect
Widened Stitch : ST3QFdJj : StitchUpgrade_Uncommon_Range_StatusEffect
Sewing Stitch : 9WhgP8xX : StitchUpgrade_Uncommon_Thread_StatusEffect
Weave : LIaLDEUE : ThreadUpgrade_CooldownElemental_StatusEffect
Weave : hqeS39ef : ThreadUpgrade_CooldownMagical_StatusEffect
Weave : YF2KnFvu : ThreadUpgrade_Thread_StatusEffect
Debug : MJ5S60dp : ThreadUpgrade_Epic_FreeFirst3_StatBoost_StatusEffect
Spun Threads : OYstUWNm : ThreadUpgrade_Epic_FreeFirst3_StatusEffect
Draining Threads : LXa54foz : ThreadUpgrade_Epic_Sapper_StatusEffect
Seamless Threads : 8QyHqXsd : ThreadUpgrade_Epic_Seamless_StatusEffect
Sturdy Threads : qqL6s6zV : ThreadUpgrade_Legendary_Loom_StatusEffect
Sturdy Threads : 1m49IMKd : ThreadUpgrade_Legendary_Tether_Checker_StatusEffect
Sturdy Threads : CrotBpt1 : ThreadUpgrade_Legendary_Tether_StatusEffect
Sturdy Threads : jRXK3Izf : ThreadUpgrade_Legendary_Weave_StatusEffect
Thickened Threads : gfMl2ecy : ThreadUpgrade_Rare_Damage_StatusEffect
Hexing Threads : elqWBMAT : ThreadUpgrade_Rare_Hex_StatusEffect
Sturdy Threads : 8CNGOR6D : ThreadUpgrade_Rare_Shield_StatBoost_StatusEffect
Sturdy Threads : sjMcPDju : ThreadUpgrade_Rare_Shield_StatusEffect
Critical Threads : BjgoRlLp : ThreadUpgrade_Uncommon_Crit_StatusEffect
Elemental Threads : 8AAE9n47 : ThreadUpgrade_Uncommon_Elemental_StatusEffect
Lengthy Threads : pHOrwT0f : ThreadUpgrade_Uncommon_Targetting_StatusEffect
Bulwark : sMeAE7vk : BulwarkUpgrade_Legendary_DamagePerShieldStatBoost_StatusEffect
Bulwark : yDHnT8fg : BulwarkUpgrade_Legendary_DamagePerShield_StatusEffect
Bulwark : fC69LDgS : BulwarkUpgrade_Uncommon_ShieldOnKill_StatusEffect
Dazing Ironclap : cn5MPXLC : BulwarkUpgrade_Epic_Dazed_StatusEffect
Heavy Ironclap : DK2A37UL : BulwarkUpgrade_Epic_Momentum_StatusEffect
Thunderous Ironclap : YHX6IjX5 : BulwarkUpgrade_Epic_Shocked_StatusEffect
Slam : ySJuq824 : BulwarkUpgrade_Legendary_GroundSlam_StatBoost_StatusEffect
Slam : EM1Kadsw : BulwarkUpgrade_Legendary_GroundSlam_StatusEffect
Hardened Ironclap : yLSjfRd1 : BulwarkUpgrade_Rare_Damage_StatusEffect
Prepared Ironclap : O1qrMxwT : BulwarkUpgrade_Rare_FreeFirstTime_StatusEffect
Frozen Ironclap : 5qK6R0h8 : BulwarkUpgrade_Rare_Frostbite_StatusEffect
Broad Ironclap : SV32vXRX : BulwarkUpgrade_Uncommon_Range_StatusEffect
Shielding Ironclap : wD7tsSNB : BulwarkUpgrade_Uncommon_Shield_Check_StatusEffect
Shielding Ironclap : 07GypWTE : BulwarkUpgrade_Uncommon_Shield_StatusEffect
Spiked Ironclap : zTaGE6An : BulwarkUpgrade_Uncommon_Spiked_StatusEffect
Seismic Slam : GeWwtCkt : SeismicSlamUpgrade_Legendary_NoResolve_StatusEffect
Seismic Slam : GpOywhIA : SeismicSlam_Uncommon_Broken_StatusEffect
Seismic Slam : nEDHtRfI : SeismicSlam_Uncommon_ShatterUpgrade_StatusEffect
Critical Seismic Slam : MSASHSQU : SeismicSlam_Epic_CritDamage_StatusEffect
Crushing Seismic Slam : aGGtaXfK : SeismicSlam_Epic_CrushDamage_StatusEffect
Discounted Seismic Slam : zaqLyWL9 : SeismicSlam_Epic_Mana_StatusEffect
Earthquake Magnitude : Q176BV0H : SeismicSlamUpgrade_Legendary_Earthquake_StatBoost_StatusEffect
Debug : e2KNnB3h : SeismicSlamUpgrade_Legendary_Earthquake_StatusEffect
Debug : E5sorfxQ : SeismicSlamUpgrade_Legendary_Retaliate_StatusEffect
Freezing Seismic Slam : NI6Gfu2f : SeismicSlam_Rare_Frostbite_StatusEffect
Shattering Seismic Slam : jxOrOQG5 : SeismicSlam_Rare_Shatter_StatusEffect
Shielding Seismic Slam : zX3CqV3q : SeismicSlam_Rare_Shield_StatusEffect
Quickened Seismic Slam : WeyObvHY : SeismicSlam_Uncommon_Cooldown_StatusEffect
Dense Seismic Slam : 44J20Mbm : SeismicSlam_Uncommon_DamageUpgrade_StatusEffect
Massive Seismic Slam : p99SDc4H : SeismicSlam_Uncommon_Damage_StatusEffect
Debug : HHgNUGaw : ShieldBashUpgrade_Legendary_ManaOnShieldStatBoost_StatusEffect
Shield Bash : 2exsVMG2 : ShieldBashUpgrade_Legendary_ManaOnShield_StatusEffect
Critical Shield Bash : bNPg5USQ : ShieldBashUpgrade_Epic_Crit_StatusEffect
Charged Shield Bash : 6NwrqCKG : ShieldBashUpgrade_Epic_Damage_StatusEffect
Discounted Shield Bash : HAtp697A : ShieldBashUpgrade_Epic_ManaOnFirst_StatusEffect
Debug : XNBvGlW2 : ShieldBashUpgrade_Legendary_BatteringRam_StatusEffect
Steamrolled : 2RJXCply : ShieldBashUpgrade_Legendary_Headbutt_StatusEffect
Shield Bash : 9DBvN485 : ShieldBashUpgrade_Legendary_ShieldSlam_StatusEffect
Shattering Shield Bash : KeJkrn1v : ShieldBashUpgrade_Rare_Shatter_StatusEffect
Stunning Shield Bash : 0zuISyTj : ShieldBashUpgrade_Rare_Stun_StatusEffect
Bolstered Shield Bash : KGGC0nmS : ShieldBashUpgrade_Rare_Targetting_StatusEffect
Quickened Shield Bash : d1c1VA7T : ShieldBashUpgrade_Uncommon_Cooldown_StatusEffect
Shielding Shield Bash : 5lMp1CzR : ShieldBashUpgrade_Uncommon_Shield_StatusEffect
Spiked Shield Bash : tVINa5U4 : ShieldBashUpgrade_Uncommon_Spiked_StatusEffect
Discounted Cryoclasm : b7NMU7Cq : CryostasisUpgrade_Epic_CostReduction_StatusEffect
Potent Cryoclasm : SQS744bx : CryostasisUpgrade_Epic_Damage_StatusEffect
Commanding Cryoclasm : yhgsB2vC : CryostasisUpgrade_Epic_Drone_ApplyDrone_StatusEffect
Commanding Cryoclasm : d4FNvzgB : CryostasisUpgrade_Epic_Drone_StatusEffect
 : rExJc7xq : CryostasisUpgrade_Legendary_Eye_Stats_StatusEffect
Eye of the Storm : 7Kmwdznj : CryostasisUpgrade_Legendary_Eye_StatusEffect
Shielding Cryoclasm : L5dFtzpT : CryostasisUpgrade_Legendary_Winter_StatusEffect
Deep Freeze Cryoclasm : QBbIux2k : CryostasisUpgrade_Rare_AddFrostbite_StatusEffect
Dazing Cryoclasm : fwJcfG7A : CryostasisUpgrade_Rare_Dazed_StatusEffect
Marking Cryoclasm : x1Qr3RQ3 : CryostasisUpgrade_Rare_Marked_StatusEffect
Quickened Cryoclasm : 1pfBU4hL : CryostasisUpgrade_Uncommon_CD_StatusEffect
Frosty Cryoclasm : o2fpbmQX : CryostasisUpgrade_Uncommon_Frostbite_StatusEffect
Shielding Cryoclasm : vJ9M8Wtc : CryostasisUpgrade_Uncommon_Shielding_StatusEffect
Quickening Mission Leader : xxJedILr : MissionLeaderUpgrade_Epic_CDReduction_StatusEffect
Shotcaller Mission Leader : lmHUmdx0 : MissionLeaderUpgrade_Epic_Marked_StatusEffect
Resistant Mission Leader : 7mg7707z : MissionLeaderUpgrade_Epic_Resistant_StatusEffect
Arctic Commander : eDSLn3Xf : MissionLeaderUpgrade_Legendary_ArcticCommander_StatusEffect
Frosty Leader : Oq3JTKhI : MissionLeaderUpgrade_Legendary_Trailblazer_StatusEffect
Fleet Commander Mission Leader : lUxxREsV : MissionLeaderUpgrade_Rare_AddDrone_StatusEffect
Commanding Mission Leader : UNaVfpKw : MissionLeaderUpgrade_Rare_DroneDamage_StatusEffect
Prepared Mission Leader : FctjABue : MissionLeaderUpgrade_Rare_FreeFirstTime_StatusEffect
Quickened Mission Leader : IsCAe0qE : MissionLeaderUpgrade_Uncommon_Cooldown_StatusEffect
Frosty Leader : SrgnzL1v : MissionLeaderUpgrade_Uncommon_Frostbite_Buff_StatusEffect
Frosty Leader : Y0NpI0sj : MissionLeaderUpgrade_Uncommon_Frostbite_StatusEffect
Spiked Leader : NQd9bE7X : MissionLeaderUpgrade_Uncommon_Spiked_StatusEffect
Invigorating Chillazer : EFIgYxfF : ZapUpgrade_Epic_APOnHit_StatusEffect
Synergizing Chillazer : jTMn7Fja : ZapUpgrade_Epic_ReduceCooldownMissionLeader_StatusEffect
Shocking Chillazer : k7fA5qCk : ZapUpgrade_Epic_Shocked_StatusEffect
 : zCrTCI7D : ZapUpgrade_Legendary_BigGameHunter_Baseline_StatusEffect
Big Game Hunter : q8s7rQAG : ZapUpgrade_Legendary_BigGameHunter_OnHit_StatusEffect
Freezing Ray : ooBgUlqn : ZapUpgrade_Legendary_FreezingRay_StatusEffect
Critical Chillazer : EjPyv5oz : ZapUpgrade_Rare_CritDamage_StatusEffect
Prepared Chillazer : 0KutlnbC : ZapUpgrade_Rare_FreeFirstTime_StatusEffect
Shredding Chillazer : EfB5YW4R : ZapUpgrade_Rare_HexShattered_StatusEffect
Frosty Chillazer : pEb5pKOa : ZapUpgrade_Uncommon_AddFrostbite_StatusEffect
Potent Chillazer : FCA450Y5 : ZapUpgrade_Uncommon_Damage_StatusEffect
Long Chillazer : rXmPJC1q : ZapUpgrade_Uncommon_Targetting_StatusEffect
Invigorating Eruption : EkQDew86 : ChiEruption_Epic_APOnHit_StatusEffect
Cataclysmic Eruption : 7hhzNhxF : ChiEruption_Epic_DamagePoison_StatusEffect
Discounted Eruption : pFPb0BPn : ChiEruption_Epic_Discount_StatusEffect
Combo Eruption : NfRM222l : ChiEruption_Rare_ComboBonus_StatusEffect
Overflowing Eruption : xsq0gYe0 : ChiEruption_Rare_RSDiscount_Count_StatusEffect
Overflowing Eruption : hAkF9j0v : ChiEruption_Rare_RSDiscount_StatusEffect
Sapping Eruption : A5Qj9fNU : ChiEruption_Rare_Sap_StatusEffect
Critical Eruption : kS8Hc4Hw : ChiEruption_Uncommon_Crit_StatusEffect
Blighted Chi Eruption : WbIqhHj6 : ChiEruption_Uncommon_Poison_StatusEffect
Benevolent Eruption : FzrSM5c3 : ChiEruption_Uncommon_ShieldHeal_StatusEffect
Crushing Fist : VGpI6aJJ : InfusedFistUpgrade_Epic_CollisionDamage_StatusEffect
Crushing Fist : Pz86OjCd : InfusedFistUpgrade_Epic_Damage_StatusEffect
Plague Fist : UpB03atH : InfusedFistUpgrade_Epic_Poison_StatusEffect
 : 1q428Ux9 : InfusedFistUpgrade_Legendary_Frenzy_StatusEffect
Infusion : fbgjeMlH : InfusedFistUpgrade_Legendary_Infusion_StatusEffect
Prepared Fist : 9W3GqF4O : InfusedFistUpgrade_Rare_CheapFirstTime_StatusEffect
Stunning Fist : A16t5Fdw : InfusedFistUpgrade_Rare_Dazed_StatusEffect
Follow Up Fist : ShFvkDhG : InfusedFistUpgrade_Rare_Movement_StatusEffect
Impact Fist : 5QRBRwH5 : InfusedFistUpgrade_Uncommon_ColDamage_StatusEffect
Critical Fist : XEDL0tAR : InfusedFistUpgrade_Uncommon_Crit_StatusEffect
Virulent Fist : GMvIf7zP : InfusedFistUpgrade_Uncommon_PoisonSecondary_StatusEffect
Sap Fist : fkOFB2u4 : InfusedFistUpgrade_Uncommon_Sap_StatusEffect
Ending Runic Strike : dqefDltR : RunicStrike_Epic_ComboCostReduction_StatusEffect
Ending Runic Strike : EpGL1U1X : RunicStrike_Epic_Combo_Damage_StatusEffect
Punishing Runic Strike : 9zJbCB9W : RunicStrike_Epic_CritStats_CritChance_StatusEffect
Punishing Runic Strike : Qy1DqovM : RunicStrike_Epic_CritStats_CritDamage_StatusEffect
Punishing Runic Strike : JtlDVYoW : RunicStrike_Epic_CritStats_StatusEffect
Sapping Runic Strike : FclNwo0p : RunicStrike_Epic_Sap_StatusEffect
Ending Runic Strike : 43uLdeHU : RunicStrikeUpgrade_Legendary_DeathPalm_PoisonDmg_StatusEffect
Sundering Runic Strike : 3zJ0VQE5 : RunicStrike_Rare_HexShattered_StatusEffect
Infusing Runic Strike : TNEfmyT5 : RunicStrike_Rare_Infusion_StatusEffect
Venomous Runic Strike : rFg0MNcB : RunicStrike_Rare_Poison_StatusEffect
Magic Runic Strike : dYxAgYzL : RunicStrike_Uncommon_BonusMagic_StatusEffect
Physical Runic Strike : t4yyjzqJ : RunicStrike_Uncommon_BonusPhysical_StatusEffect
Swift Runic Strike : WrtVQHBk : RunicStrike_Uncommon_Movement_StatusEffect
Long Runic Strike : 0NvR2goD : RunicStrike_Uncommon_Targetting_StatusEffect
Turtle Spear : X2NhREuv : CelestialUpgrade_Epic_Evasion_StatusEffect
Electrifying Spear : HeJMa0UO : CelestialUpgrade_Epic_Shock_Manager_StatusEffect
Electrifying Spear : 5TPpN79m : CelestialUpgrade_Epic_Shock_StatusEffect
Smiting Spear : kna89MD1 : CelestialUpgrade_Epic_Smite_StatusEffect
Empowering Spear : H0MWYopX : CelestialUpgrade_Legendary_GoL_StatusEffect
Brigand's Spear : N7LOQwvK : CelestialUpgrade_Rare_BleedShatter_StatusEffect
Hunting Spear : WUE6Bzpg : CelestialUpgrade_Rare_CooldownRange_StatusEffect
Empowering Spear : LHoKkQt9 : CelestialUpgrade_Rare_Velocity_StatusEffect
Deadly Spear : Fvgc5Ixs : CelestialUpgrade_Uncommon_DamageCrit_StatusEffect
Marking Spear : dMMWIBrX : CelestialUpgrade_Uncommon_Marked_StatusEffect
Shielding Spear : DbWTAIJt : CelestialUpgrade_Uncommon_Shield_StatusEffect
Bloodthirsty Impale : clH6wkEE : ImpaleUpgrade_Epic_Bleed_StatusEffect
Skirmisher's Impale : 1NeB6c6k : ImpaleUpgrade_Epic_DamageDiscountEffect_StatusEffect
Skirmisher's Impale : tumSTBMC : ImpaleUpgrade_Epic_DamageDiscount_StatusEffect
Thundering Impale : SDNGJ2oW : ImpaleUpgrade_Epic_SmiteMore_StatusEffect
Escalating Impale : q9Cly9NM : ImpaleUpgrade_Legendary_DivineStrike_CritDamage_StatusEffect
Escalating Impale : XWfHFvQ7 : ImpaleUpgrade_Legendary_DivineStrike_Manager_StatusEffect
Lightning Rod : kc10RgYI : ImpaleUpgrade_Legendary_LR_InflictSmiteWeak_StatusEffect
Escalating Impale : m4G4k6zE : ImpaleUpgrade_Legendary_Warspear_DamageStats_StatusEffect
Deflecting Impale : TX99eM80 : ImpaleUpgrade_Rare_Shield_StatusEffect
Smiting Impale : mFwW1znk : ImpaleUpgrade_Rare_Smite_StatusEffect
Battlethirsty Impale : 55BQqhmM : ImpaleUpgrade_Rare_Vigor_StatusEffect
Vicious Impale : o69MQu6G : ImpaleUpgrade_Uncommon_Bleed_StatusEffect
Escalating Impale : EPfhATtJ : ImpaleUpgrade_Uncommon_CritDamageStats_StatusEffect
Escalating Impale : yvB8kzO3 : ImpaleUpgrade_Uncommon_CritDamage_StatusEffect
Deadly Impale : gMk1kAxb : ImpaleUpgrade_Uncommon_DamageCrit_StatusEffect
Bonebreaking Whirlwind : 7xgv0KKE : WhirlwindUpgrade_Epic_DamageShatter_StatusEffect
Elusive Whirlwind : blI4AWVJ : WhirlwindUpgrade_Epic_GainEvasiveVelocity_StatusEffect
Hunter's Whirlwind : GadCEYHN : WhirlwindUpgrade_Epic_Marked_StatusEffect
Crimson Edge : q1clzPcg : WhirlwindUpgrade_Legendary_CrimsonEdge_GainBleedDamage_StatusEffect
 : 7GXyfoQT : WhirlwindUpgrade_Legendary_Stormcaller_SmiteProc_StatusEffect
Escalating Impale : 2mMGBJEq : WhirlwindUpgrade_Rare_GainCritDamage_Stats_StatusEffect
Escalating Whirlwind : MvBWtgkh : WhirlwindUpgrade_Rare_GainCritDamage_StatusEffect
Sturdy Whirlwind : KXOWt0o7 : WhirlwindUpgrade_Rare_GainVigor_StatusEffect
Smiting Whirlwind : mFBPsu92 : WhirlwindUpgrade_Rare_Smite_StatusEffect
Vicious Whirlwind : 6INUUWpG : WhirlwindUpgrade_Uncommon_Bleed_StatusEffect
Deadly Whirlwind : MBcxrG2U : WhirlwindUpgrade_Uncommon_DamageCrit_StatusEffect
Deflecting Whirlwind : 1FjkDBV5 : WhirlwindUpgrade_Uncommon_Shield_StatusEffect
Gain 1 <sprite name="Resource_Mana"><color=#03B3B0><b>Will</b></color> whenever you gain <sprite name="Stat_Shield"><color=#57AAF1><b>Shield</b></color>. Maximum of 2 <sprite name="Resource_Mana"><color=#03B3B0><b>Will</b></color> per turn. : la1BLbq4 : VestigeAll_Rare_GoldOnMana_StatusEffect
 : 2pyH0wdy : VestigeAll_HealOnHitting_StatusEffect
 : A6Low9ld : VestigeAll_Rare_MagicOnKill_StatusEffect
Deal +10 damage on your third action. : UlCsA87e : VestigeAll_MoreDamageEachAction2_StatusEffect
 : m9El95my : VestigeAll_MoreDamageEachAction_AddDamage_StatusEffect
Deal +5 damage on your second action : otBkOgKT : VestigeAll_MoreDamageEachAction_StatusEffect
Debug : PmQdT3no : VestigeAll_Epic_ReactivePauldronsStatBoost_StatusEffect
 : pzf8VCtF : VestigeAll_Epic_ReactivePauldrons_StatusEffect
When you use an magical ability, 25% chance to apply Frostbite or Burn. : ENSnU2gl : VestigeAll_WheelofElements_StatusEffect
 : AzY4jGeD : VestigeC01_PheonixFlames_StatusEffect
You count as having +2 threads : Ba5n5bxH : VestigeC04_LaidRope_StatusEffect
Whenever a Threaded unit is hit, deal 6 damage. : nUfJrNmu : VestigeC04_LivingStrands_StatusEffect
Threaded units take 5 damage every turn. : QtQt8VCT : VestigeC04_SqueezingThreads_StatusEffect
Kinetic Conversion : gIRcxFQ1 : VestigeC05_KineticConversion_StatBoost_StatusEffect
When you get hit, you deal +10% damage until for your next attack. : CoHd3XUy : VestigeC05_KineticConversion_StatusEffect
Take 1 damage per turn : H6k9RDs8 : Season1_010_Scribe_GremlinIII_StatusEffect
Take 1 damage per combat. : B5CqIJ56 : Season1_010_Scribe_GremlinII_StatusEffect
Take 1 damage per turn : LNINKcVn : Season1_010_Scribe_GremlinIV_StatusEffect
Invulnerable : l50sn34E : Captor_DamageReduction_StatusEffect
Soulshield : PM7hImrC : Captor_DamageResistance_StatusEffect
Debug : 3Jb6REgE : Captor_DamageThresholdReduction_StatusEffect
Soulshield : 4R5XM2cK : Captor_Exclusion_StatusEffect
The Captor : uJUCfeBu : Captor_StatusEffect
 : 7pmV38bD : Captor_ApplyRandomBuff_DummyVFX_StatusEffect
Summoning : dndhvJWp : Captor_SpawningMinionsManager_StatusEffect
Summoning : kylp1Jop : Captor_SpawningMinions_StatusEffect
 : 7q1w01bO : VestigeAll_Common_AddMarked_StatusEffect
35% chance to add Frostbite on hit. : 7TPOPYUr : VestigeAll_Common_BleedOnBeingHit_StatusEffect
 : M6kRcmk9 : VestigeAll_Common_Braced_StatusEffect
 : eEuBq5wl : VestigeAll_Common_BuffThenDebuff_DamageMult_StatusEffect
 : 2PMGdf7a : VestigeAll_Common_BuffThenDebuff_StatusEffect
 : bA0yLMnm : VestigeAll_Common_BurnOnBeingHit_StatusEffect
 : kKCOs9Nk : VestigeAll_Common_CDOnTurn_StatusEffect
Debug : Ce2kUkPU : VestigeAll_Common_ChanceAP_StatusEffect
Debug : B5VQHdFv : VestigeAll_Common_ChanceMana_StatusEffect
 : aVIDdLRG : VestigeAll_Common_Evasive_StatusEffect
35% chance to add Frostbite on hit. : 8bAf6qhp : VestigeAll_Common_FrostbiteOnTurn_StatusEffect
 : 6adA1mu3 : VestigeAll_Common_ManaOnFirstTurn_StatusEffect
Powder Monkey’s Stockpile : kwDgYJ3F : VestigeAll_Uncommon_PhysicalOnCD_StatBoost_StatusEffect
 : NKSJvWR1 : VestigeAll_Uncommon_PhysicalOnCD_StatusEffect
 : n78uDV7a : VestigeAll_Common_PhysicalOnCombatEnd_StatusEffect
Debug : ebaLbpEH : VestigeAll_Common_PhysicalOnTurn_Movement_StatusEffect
 : o8hB6nWt : VestigeAll_Common_PhysicalOnTurn_StatusEffect
 : 94lFjQ3R : VestigeAll_Common_Poisonous_StatusEffect
 : rWarDv12 : VestigeAll_Common_QuietMetronome_StatusEffect
 : FLgkDRQn : VestigeAll_Common_ShatteredWillOnCrit_InCombat_StatusEffect
 : XnVWQU5b : VestigeAll_Common_ShatteredWillOnCrit_StatusEffect
 : jo6XxyVy : VestigeAll_Common_ShieldOnOrb_StatusEffect
 : uh2kkMgT : VestigeAll_Common_Spiked_StatusEffect
Stroke of Genius : X5jryQ8S : VestigeAll_Common_StartingMP_Debuff_StatusEffect
 : IAU5BJvC : VestigeAll_Common_StartingMP_StatusEffect
 : C7EVIhW6 : VestigeAll_Common_SteadyTortoise_StatusEffect
Verdant Seed : I4hHLXNl : VestigeAll_Common_VerdantSeed_StatBoost_StatusEffect
 : Pd9pETQb : VestigeAll_Common_VerdantSeed_StatusEffect
 : IKx67Djg : VestigeAll_Uncommon_BleedOnHit_StatusEffect
Debug : BXJkTRzY : VestigeAll_Uncommon_BuffOnOrb_StatusEffect
 : jj3Ggm3v : VestigeAll_Uncommon_BurnOnOrb_StatusEffect
Debug : GxSTRnA8 : VestigeAll_Uncommon_ChanceCD_StatusEffect
Debug : ERh6j0Ed : VestigeAll_Uncommon_CooldownOnOrb_StatusEffect
 : PzkrxXQL : VestigeAll_Uncommon_CritCD_StatusEffect
Twin Fangs : OYSQBRl3 : VestigeAll_Uncommon_CritChanceBuild_StatBoost_StatusEffect
 : bY1otoz1 : VestigeAll_Uncommon_CritChanceBuild_StatusEffect
Debug : xdf2Q8VN : VestigeAll_Uncommon_DamageOnBeingHit_StatusEffect
 : G11fMX81 : VestigeAll_Uncommon_DamageOnOrb_StatusEffect
Unstable Circuitry : 936P78cJ : VestigeAll_Uncommon_DamageOnShield_Hidden_StatusEffect
Verdant Seed : jxB5AUdW : VestigeAll_Uncommon_DamageOnShield_StatusEffect
 : oIR61cLN : VestigeAll_Uncommon_DodgeOnMove_StatusEffect
 : tDTEGPrx : VestigeAll_Uncommon_Flameo_StatusEffect
Debug : T0WovNeU : VestigeAll_Uncommon_FragileMP_Checker_StatusEffect
 : T85KPOxU : VestigeAll_Uncommon_FragileMP_StatusEffect
 : alFuwNMt : VestigeAll_Uncommon_FrostbiteAll_StatusEffect
 : kgkMIvFY : VestigeAll_Uncommon_FrostbiteOnBeingHit_Hidden_StatusEffect
 : LAgXUKGa : VestigeAll_Uncommon_FrostbiteOnBeingHit_StatusEffect
 : ndn1RIwq : VestigeAll_Uncommon_FrostbiteOnOrb_StatusEffect
 : pqQTdjWy : VestigeAll_Uncommon_GoldOnBeingHit_Counter_StatusEffect
Debug : RWjg3uLX : VestigeAll_Uncommon_GoldOnBeingHit_StatusEffect
Cheescards : GDdMsJ60 : VestigeAll_Uncommon_GoldOnCrit_Counter_StatusEffect
 : aOvS7SbP : VestigeAll_Uncommon_GoldOnCrit_StatusEffect
 : EVNagLP1 : VestigeAll_Uncommon_HealOnTurn_StatusEffect
35% chance to add Frostbite on hit. : ry0WWwwA : VestigeAll_Uncommon_KwillingOnCombat_StatusEffect
Tarnished Treasure : TrRKdIyp : VestigeAll_Common_MagicalOnCD_StatBoost_StatusEffect
 : r52ret7l : VestigeAll_Common_MagicalOnCD_StatusEffect
Magic Harmonizing Whistle : jwgjj9f4 : VestigeAll_Uncommon_MagicAndPhysical_Magic_StatusEffect
Physical Harmonizing Whistle : gT0rG2UY : VestigeAll_Uncommon_MagicAndPhysical_Physical_StatusEffect
 : SkhctDT3 : VestigeAll_Uncommon_MagicAndPhysical_StatusEffect
 : X75Qafzy : VestigeAll_Uncommon_ManaIfZeroPower_StatusEffect
 : xgLBtWRx : VestigeAll_Uncommon_ManaOnCombatStart_StatusEffect
Debug : 9PUuFXMS : VestigeAll_Uncommon_ManaOnEnemyDeathStatBoost_StatusEffect
 : UwypgG0p : VestigeAll_Uncommon_ManaOnEnemyDeath_StatusEffect
 : t49t7kVr : VestigeAll_Uncommon_MoveCDs_StatusEffect
 : bpnsMM3p : VestigeAll_Uncommon_OnHitHex_StatusEffect
 : 4oDql1tN : VestigeAll_Uncommon_OnHitShatter_StatusEffect
 : QLWGsQXl : VestigeAll_Uncommon_PhysicalOnHealthMax_StatusEffect
Survivor Bonsai : e4GrW1tf : VestigeAll_Uncommon_PhysicalOnHPLostStatBoost_StatusEffect
Debug : 8K3jn24t : VestigeAll_Uncommon_PhysicalOnHPLost_IsAdded_StatusEffect
Survivor Bonsai : IAlDe5dR : VestigeAll_Uncommon_PhysicalOnHPLost_Remainder_StatusEffect
Debug : teXrMOQ3 : VestigeAll_Uncommon_PhysicalOnHPLost_StatusEffect
 : XFvslAwc : VestigeAll_Uncommon_PhysicalOnTurn_StatusEffect
Debug : y0NMk1OE : VestigeAll_Uncommon_PoisonOnCrit_StatusEffect
Deal 35 damage to the attacker when hit. : 7yGRnTWc : VestigeAll_Uncommon_PoisonOnOrb_StatusEffect
Debug : XScougHR : VestigeAll_Uncommon_PotionOnEnd_Hidden_StatusEffect
 : dFb5wX9H : VestigeAll_Uncommon_PotionOnEnd_StatusEffect
 : P6bb3rh8 : VestigeAll_Uncommon_PreciseOnDodge_StatusEffect
 : OhzKep7H : VestigeAll_Uncommon_RecursiveRing_StatusEffect
 : WccY5z9L : VestigeAll_Uncommon_ShatteredWillOnDeath_StatusEffect
 : Mqb1JaAS : VestigeAll_Uncommon_ShieldBonusOnShield_StatusEffect
Smite : 0bMpclfb : VestigeAll_Uncommon_ShieldDamage2_StatusEffect
 : dtQsdcBH : VestigeAll_Uncommon_ShieldDamage_StatusEffect
 : AUamkuWQ : VestigeAll_Uncommon_ShieldPhysical_Shielding_StatusEffect
 : jutmTcfL : VestigeAll_Uncommon_ShieldPhysical_StatusEffect
 : JRgoccHp : VestigeAll_Uncommon_SlipperyStatBooster_StatusEffect
 : sf7I8RjS : VestigeAll_Uncommon_Slippery_StatusEffect
 : 2JHLKYxH : VestigeAll_Uncommon_SneakAttack_DamageCheck_StatusEffect
 : oRcAENS7 : VestigeAll_Uncommon_SneakAttack_StatusEffect
Deal 35 damage to the attacker when hit. : xlQ7xfKA : VestigeAll_Uncommon_SpikedOnOrb_StatusEffect
Deal 35 damage to the attacker when hit. : 3EA1S90Q : VestigeAll_Uncommon_SpikedOnStart_StatusEffect
 : vxUhg4vA : VestigeAll_Uncommon_StunOnOrb_StatusEffect
 : Wxg75rTD : VestigeAll_Uncommon_Teleport_StatusEffect
Prepared Strike : oou3OBAr : PreparedStrike_StatusEffect
Your first attack in combat deals double damage. : K4csopQ9 : VestigeAll_Uncommon_UelimasWhetstone_StatusEffect
 : leO3hvRG : VestigeAll_Uncommon_VerdantSprout_StatusEffect
 : HpNDXW8W : VestigeC01_Uncommon_HeatStarter_StatusEffect
 : xeDfLnH8 : VestigeC02_Uncommon_ShurikenPouch_StatusEffect
 : sYs63sJl : VestigeC03_Uncommon_PsionicCharge_StatusEffect
Debug : 860gLdtt : VestigeC04_Uncommon_ThreadShield_Shielding_StatusEffect
 : oKs61GtU : VestigeC04_Uncommon_ThreadShield_StatusEffect
 : RwnLaYCF : VestigeC05_Uncommon_MomentumPerTurn_StatusEffect
 : fQ962QHW : VestigeC07_Uncommon_DronePerTurn_StatusEffect
Cracked Shackles : cb2FDKty : VestigeC08_Uncommon_PassiveBonusOmniDamage_OmniPower_StatusEffect
 : nXQA9cnG : VestigeC08_Uncommon_PassiveBonusOmniDamage_StatusEffect
 : xXlqg9Ve : VestigeC09_Uncommon_PassiveBonusCritDamage_CritDamage_StatusEffect
 : a1Kpunua : VestigeC09_Uncommon_PassiveBonusCritDamage_StatusEffect
 : XXBrBplF : VestigeAll_Rare_APFireCast_DamageMult_StatusEffect
 : zBmugnfE : VestigeAll_Rare_APFirstCast_StatusEffect
Pocketwatch of Alacrity : OmzCXcp1 : VestigeAll_Rare_APOnCombatEnd_AP_StatusEffect
 : IexmfI6A : VestigeAll_Rare_APOnCombatEnd_StatusEffect
 : 1YWQnIKd : VestigeAll_Rare_APOnCombatEnd_TurnCount_StatusEffect
 : l5HFHVTY : VestigeAll_Rare_APOnConsume_InCombat_StatusEffect
 : C5hCTbYa : VestigeAll_Rare_APOnConsume_StatusEffect
 : pIrHzFrj : VestigeAll_Rare_APOnMaxHealth_StatusEffect
Pressurization Tank : sgdNj1P0 : VestigeAll_Rare_BuffOnHealth_Hidden_StatusEffect
Pressurization Tank : 8gudyX3D : VestigeAll_Rare_BuffOnHealth_StatBoost_StatusEffect
 : q6r67Dkr : VestigeAll_Rare_BuffOnHealth_StatusEffect
 : mDKOGqIJ : VestigeAll_Rare_BurnOnFrostbite_StatusEffect
 : 8KJDcwYr : VestigeAll_Rare_CDFirstTurn_CDCount_StatusEffect
Acknowledgement of Exemption : EpBvvoh1 : VestigeAll_Rare_CDFirstTurn_StatusEffect
 : Pz0EkQvX : VestigeAll_Rare_ChanceDamage_StatusEffect
30% chance to add Marked on hit. : D9Gmfmq0 : VestigeAll_Rare_ChanceMarked_StatusEffect
 : S22xKBvP : VestigeAll_Rare_CritToStun_StatusEffect
 : 2eEoRvQS : VestigeAll_Rare_DamageOrb_StatusEffect
 : e2vPA1uY : VestigeAll_Rare_DiscountsOnDodge_StatusEffect
 : SIjCD22o : VestigeAll_Rare_DoubleFirstTurn_Effect_StatusEffect
 : uHSwyBvE : VestigeAll_Rare_DoubleFirstTurn_Removal_StatusEffect
 : XIRW4uy1 : VestigeAll_Rare_DoubleFirstTurn_StatusEffect
Ermong's Egg (Broken) : J446SYXF : VestigeAll_Rare_ErmongsEgg_BrokenNotifier_StatusEffect
Ermong's Egg : zy9Jwb4V : VestigeAll_Rare_ErmongsEgg_HatchedNotifier_StatusEffect
Ermong's Egg : 3hzSbORg : VestigeAll_Rare_ErmongsEgg_StatusEffect
 : BVzCz9gu : VestigeAll_Rare_EvasiveOnTurn_StatusEffect
 : 91cY3QT5 : VestigeAll_Rare_FireHeart_StatusEffect
 : vhlUqdot : VestigeAll_Rare_FireOnHit_StatusEffect
 : 6j9NMUyP : VestigeAll_Rare_FirstHitFrostbite_StatusEffect
Stoneblossom : GgAbYPgg : VestigeAll_Rare_GarnetKeystoneStatBoost_StatusEffect
 : R3KHlLtO : VestigeAll_Rare_GarnetKeystone_StatusEffect
 : XSuInF19 : VestigeAll_Rare_GlassCannon_StatusEffect
50% chance to deal an additional 10 damage on hitting. : 2SCqNLKk : VestigeAll_Rare_GoldOnConsume_StatusEffect
 : cv260k6j : VestigeAll_Rare_GoldOnEnemyDeath_StatusEffect
Pendant of the Weaver : zehSTz85 : VestigeAll_Rare_GrenalasPendant_StatusEffect
Pendant of the Weaver : AvCKs7bU : VestigeAll_Rare_GrenalasPendant_Threshold2_StatusEffect
Pendant of the Weaver : KFyPyLev : VestigeAll_Rare_GrenalasPendant_Threshold_StatusEffect
Heal 1 on taking damage. : ghU3VWRW : VestigeAll_Rare_HealOnBeingHit_StatusEffect
 : 7Bt012uM : VestigeAll_Rare_HealOnEnemyDeath_StatusEffect
 : 4TYs46xu : VestigeAll_Rare_HealOnHit_StatusEffect
 : 3fNLK4E9 : VestigeAll_Rare_InspirationOfFlame_StatusEffect
Dusk : vybBM5Nc : VestigeAll_Rare_MagicAndPhysical_Magical_StatusEffect
Dawn & Dusk : jRIxVxnC : VestigeAll_Rare_MagicAndPhysical_Mana_StatusEffect
Dawn : OTCSgMmE : VestigeAll_Rare_MagicAndPhysical_Physical_StatusEffect
 : VqEjHB7t : VestigeAll_Rare_MagicAndPhysical_StatusEffect
 : as2YtUQz : VestigeAll_Rare_ManaOnCrit_Counter_StatusEffect
 : WeGnQgyh : VestigeAll_Rare_ManaOnCrit_StatusEffect
 : jjbDgVTj : VestigeAll_Rare_ManaOnShieldDeplete_Helper_StatusEffect
 : IkWgQPqq : VestigeAll_Rare_ManaOnShieldDeplete_Mana_StatusEffect
 : Kdl0TrQW : VestigeAll_Rare_ManaOnShieldDeplete_StatusEffect
Death's Scythe : m3K58vt8 : VestigeAll_Rare_MaxHPOnKill_StatBoost_StatusEffect
 : FI9HmPeb : VestigeAll_Rare_MaxHPOnKill_StatusEffect
 : 7HTmnNzO : VestigeAll_Rare_MaxHPPerCombat_Hidden_StatusEffect
 : RlD9a3TX : VestigeAll_Rare_MaxHPPerCombat_StatusEffect
Amulet of Floral Transposition : nhCKUH3R : VestigeAll_Rare_OnDodgeBoost_StatBoost_StatusEffect
Debug : 1OIQNrwR : VestigeAll_Rare_OnDodgeBoost_StatusEffect
Debug : IAxRXwnX : VestigeAll_Rare_OrbBuff_StatusEffect
 : XzXdTs34 : VestigeAll_Rare_Overkill_ProcNotifier_StatusEffect
 : z0sOtKo8 : VestigeAll_Rare_Overkill_StatusEffect
 : OVXbNcOJ : VestigeAll_Rare_PhysicalOnOverkill_ProcNotifier_StatusEffect
 : bRfQS9Gj : VestigeAll_Rare_PhysicalOnOverkill_StatusEffect
 : 38ulN7Gq : VestigeAll_Rare_PoisonHeart_StatusEffect
Inkley Map : 0BeQOmcb : VestigeAll_Rare_PowerPerMana_StatBoost_StatusEffect
 : aRNUSQJk : VestigeAll_Rare_PowerPerMana_StatusEffect
 : Qsx6eMC4 : VestigeAll_Rare_RandomAbilityDiscount_StatusEffect
 : gjoVJgAq : VestigeAll_Rare_AllAbilityDiscount_StatusEffect
 : 2R6ql5KF : VestigeAll_Rare_ReductionOnUse_StatBoost_StatusEffect
 : thDYwvl8 : VestigeAll_Rare_ReductionOnUse_StatusEffect
Debug : KVyhMURo : VestigeAll_Rare_RootImmune_Hidden_StatusEffect
 : MoVxFchx : VestigeAll_Rare_RootImmune_StatusEffect
 : qnUpkewR : VestigeAll_Rare_ShieldOnHealthHalf_StatusEffect
 : IRe30cfH : VestigeAll_Rare_ShieldOnHit_StatusEffect
 : SlAAq59n : VestigeAll_Rare_ShockedOnTurnStart_StatusEffect
 : 35OFhaDF : VestigeAll_Rare_SmiteOnCrit_StatusEffect
 : g5f5kaL6 : VestigeAll_Rare_SpikedPerDodge_StatusEffect
 : DXeaFp4R : VestigeAll_Rare_StunOnFrostbite_StatusEffect
 : POhzQzuH : VestigeAll_Rare_StunRandom_StatusEffect
 : FwQJgSFa : VestigeAll_Rare_UnearthedRelic_StatusEffect
 : qQKXu8gQ : VestigeAll_Rare_VerdantSeedling_StatusEffect
50% chance to deal an additional 10 damage on hitting. : yXwnVJFC : VestigeAll_Rare_VigorOnBleed_StatusEffect
 : FrjC7uCQ : VestigeC01_Rare_MinerGloves_StatBoost_StatusEffect
 : 1OBFaNKN : VestigeC01_Rare_MinerGloves_StatusEffect
 : 1FcWBXtL : VestigeC02_Rare_LeftoverShuriken_StatusEffect
Frost Aura : 3GEQ8LV1 : C03_FrostAura_StatusEffect
 : ooJ5ywH2 : VestigeC03_Rare_FrostAura_StatusEffect
On your turn, if you have 2 or less Threads, Thread a random Enemy. : Skn4Hbjq : VestigeC04_PassiveWeaving_StatusEffect
Quandary Machine : DegGsxHz : VestigeC07_Rare_IncreaseDroneDamage_DroneDamage_StatusEffect
Quandary Machine : xGLlnxwh : VestigeC07_Rare_IncreaseDroneDamage_ExtraDrone_StatusEffect
 : YyPOw2Ns : VestigeC07_Rare_IncreaseDroneDamage_StatusEffect
 : evd7QNaD : VestigeC08_Rare_GainPassiveBuilderOnTurnStart_StatusEffect
 : NG1Me9tG : VestigeC09_Rare_GainPassiveOnTurnStart_StatusEffect
 : xGJIPEgl : VestigeAll_Epic_AllyHeal_Counter
 : v04E9FOe : VestigeAll_Epic_AllyHeal_StatusEffect
Debug : S3nFNSa4 : VestigeAll_Epic_APPerTurn_StatusEffect
 : BnnTpxIc : VestigeAll_Epic_BurnDamageOnBurn_StatusEffect
 : c44jMUXa : VestigeAll_Epic_CDPerBinding_StatusEffect
 : 63uFbs2h : VestigeAll_Epic_CritCD_StatusEffect
Dice of Fate : TTskvno7 : VestigeAll_Epic_D20_Counter_StatusEffect
 : Q6lUUyJg : VestigeAll_Epic_D20_StatusEffect
 : 5lakN1L3 : VestigeAll_Epic_DamageRandom_StatusEffect
 : 4pWscdeW : VestigeAll_Epic_FrostbiteOnBurn_StatusEffect
 : 3nLuWjFU : VestigeAll_Epic_FrostbiteProc_StatusEffect
 : aAHIE6IM : VestigeAll_Epic_APOnEnemyDefeat_StatusEffect
Debug : qW42k54B : StoredEnergy_Hidden_StatusEffect
Stored Energy : kF4uYAze : StoredEnergy_StatusEffect
Stored Energy : cmEBxVuT : VestigeAll_Epic_ImpactExplosives_StatusEffect
Sugar Crash : 9aGIhoeH : SugarCrash_StatusEffect
Sugar Rush : tWBg6WKV : SugarRush_StatusEffect
 : TwLCUAJr : VestigeAll_Epic_KarnivolKandy_StatusEffect
 : 2NGecxNR : VestigeAll_Epic_MisersPurse_StatusEffect
 : prF3Eqvk : VestigeAll_Epic_MoveOnFirstTurn_StatusEffect
 : OjVOGM6Y : VestigeAll_Epic_OnKillReducePhysicalCosts_StatusEffect
 : C4qOY53L : VestigeAll_Epic_OrbSpawn_StatusEffect
Bone Calcifier : 6N24h4wN : VestigeAll_Epic_PhysicalOnBeingHit_PhysBuff_StatusEffect
 : rMPxCEFf : VestigeAll_Epic_PhysicalOnBeingHit_StatusEffect
 : t1c2B3eK : VestigeAll_Epic_ShaheenShadow_StatusEffect
 : yFmRXzGI : VestigeAll_Epic_ShatteredWillOnCast_StatusEffect
 : bqnIVt5b : VestigeAll_Epic_SmiteAll_StatusEffect
Armored Porcupine : xJkF8abO : VestigeAll_Epic_SpikedOnShield_StatusEffect
 : jco9Kuc4 : VestigeC01_Epic_BurnHeat_Hidden_StatusEffect
 : IqbGYLP9 : VestigeC01_Epic_BurnHeat_StatusEffect
 : l9wKrCbQ : VestigeC01_Epic_BurnHeat_VFX_StatusEffect
 : VEg15mPN : VestigeC02_Epic_ShurikenPouch_StatusEffect
Marking Aura : GCGIBk8w : C03_MarkingAura_StatusEffect
 : 5nWbfvx7 : VestigeC03_Epic_MarkingAura_StatusEffect
 : yMo6rm71 : VestigeC04_Epic_ThreadDamage_StatusEffect
 : dbMu4xYn : VestigeC05_Epic_APPerMomentum_StatusEffect
 : aAX0mwd1 : VestigeC07_Epic_BuffMissionLeader_StatusEffect
 : L8Jr0STq : VestigeC08_Epic_PowerOnComboUse_AP_StatusEffect
 : nLwXCmtA : VestigeC08_Epic_PowerOnComboUse_StatusEffect
 : OVOp0gdS : VestigeC09_Epic_BonusSmiteDamage_SmiteDamage_StatusEffect
 : AvhsSR8E : VestigeC09_Epic_BonusSmiteDamage_StatusEffect
 : LFjtjFAE : VestigeAll_Legendary_APOnMaxHP_StatusEffect
Debug : xuluNOHX : VestigeAll_Legendary_APOrb_ItemEffect_StatusEffect
 : nWI0e05j : VestigeAll_Legendary_APPerGold_StatusEffect
Bloodletter : 3QkTJrgH : VestigeAll_Legendary_Bloodletter_DamageBoost_StatusEffect
 : zfDTAGhg : VestigeAll_Legendary_Bloodletter_StatusEffect
Disassembly Prototype #3 : S2czgvJT : VestigeAll_Legendary_CombinatoricGate_AP_StatusEffect
Disassembly Prototype #4 : fPsHE9EH : VestigeAll_Legendary_CombinatoricGate_Crit_StatusEffect
Disassembly Prototype #5 : Q5Yjn2kC : VestigeAll_Legendary_CombinatoricGate_Mana_StatusEffect
Disassembly Prototype #2 : 9QVukzGM : VestigeAll_Legendary_CombinatoricGate_MP_StatusEffect
Disassembly Prototype #1 : Q4KK6RwC : VestigeAll_Legendary_CombinatoricGate_PP_StatusEffect
Debug : EmQreQ04 : VestigeAll_Legendary_CombinatoricGate_RandomCounter_StatusEffect
Debug : PuWTyENF : VestigeAll_Legendary_CombinatoricGate_Stacking_StatusEffect
 : cAGJzFS7 : VestigeAll_Legendary_CombinatoricGate_StatusEffect
 : c2ahuE2C : VestigeAll_Legendary_ConserveWill_ManaCounter_StatusEffect
 : Dk82TezJ : VestigeAll_Legendary_ConserveWill_StatBoost_StatusEffect
 : Ja52MClF : VestigeAll_Legendary_ConserveWill_StatusEffect
Gaze : BxQ9fMPH : Gaze_StatusEffect
 : 70HgDehn : VestigeAll_Legendary_CriticalAspect_StatusEffect
 : lXlHYXaD : VestigeAll_Legendary_DamageOnCrit_StatusEffect
50% chance to deal an additional 10 damage on hitting. : Cb0YRRVu : VestigeAll_Epic_DamageOnHit_StatusEffect
The Trickster's Hook : b8Cf6kmo : VestigeAll_Legendary_Dodge_StatBoost_StatusEffect
 : dgYOD6It : VestigeAll_Legendary_Dodge_StatusEffect
 : LazVstEE : VestigeAll_Legendary_DoubleSpiked_Counter_StatusEffect
Debug : 90a7MC0j : VestigeAll_Legendary_DoubleSpiked_Hidden_StatusEffect
 : khGk7vvA : VestigeAll_Legendary_DoubleSpiked_StatusEffect
 : 57Pv395c : VestigeAll_Legendary_Infernal_Counter_StatusEffect
Debug 2 : 5qTYa9ec : VestigeAll_Legendary_Infernal_Hidden_StatusEffect
 : fFmWdY2k : VestigeAll_Legendary_Infernal_StatusEffect
 : SK6IeNLp : VestigeAll_Legendary_ManaOnAction_Manager_StatusEffect
 : Mbp5Hv8W : VestigeAll_Legendary_ManaOnAction_StatusEffect
 : lWNHKBTL : VestigeAll_Legendary_ManaSapper_StatusEffect
 : GAHW5r4K : VestigeAll_Legendary_NimsOath_StatusEffect
 : auPxMAXy : VestigeAll_Legendary_OhmicOrbWalkers_StatusEffect
Window to Eternal Longing : 4WTwVT4C : VestigeAll_Legendary_PhysicalOnHeal_Base_StatusEffect
Window to Eternal Longing : lBFDzVow : VestigeAll_Legendary_PhysicalOnHeal_InCombat_StatusEffect
Window to Eternal Longing : XbQOzVDg : VestigeAll_Legendary_PhysicalOnHeal_StatusEffect
Byron's Joke : A70y1yyJ : VestigeAll_Legendary_PosessedItem_Buff_Joke_StatusEffect
Byron's Encouragement : twJOpbKT : VestigeAll_Legendary_PosessedItem_Buff_Motivation_StatusEffect
Byron's Poem : WmFwYsIo : VestigeAll_Legendary_PosessedItem_Buff_Poem_StatusEffect
Debug : AF41fAcy : VestigeAll_Legendary_PosessedItem_Counter_StatusEffect
Debug : h3XvomVk : VestigeAll_Legendary_PosessedItem_DeathCounter_StatusEffect
Debug : LpxyVeha : VestigeAll_Legendary_PosessedItem_PickedUp_StatusEffect
Debug : AgBlC3I3 : VestigeAll_Legendary_PosessedItem_Removed_StatusEffect
Byron's Words of Inspiration : YcWVf3Ut : VestigeAll_Legendary_PosessedItem_StatBoost_StatusEffect
 : EAYSAD7L : VestigeAll_Legendary_PosessedItem_StatusEffect
Prey : nCSa66TN : Hunted_StatusEffect
Devoured Prey : 4ruP1Kqu : Predator_StatusEffect
 : IW5Blhgt : VestigeAll_Legendary_PredatorsQuintessence_StatusEffect
 : zuKnadrL : VestigeAll_Legendary_ShatteredWillOnHit_StatusEffect
 : gzakfSKL : VestigeAll_Legendary_ShieldOnDamage_StatBoost_StatusEffect
 : 4Y9h1Dpd : VestigeAll_Legendary_ShieldOnDamage_StatusEffect
 : JJvSNLrh : VestigeAll_Legendary_ShockedOnHit_Setup_StatusEffect
 : nxyUUOwN : VestigeAll_Legendary_ShockedOnHit_StatusEffect
 : feWBgDVn : VestigeAll_Legendary_SmiteAgain_StatusEffect
Debug : TuUlSO8e : TaetraTwin_Count_StatusEffect
Debug : rac4LHMP : TaetraTwin_Randomizer_StatusEffect
 : YosSc7pB : VestigeAll_Legendary_TaetraTwin_StatusEffect
 : N81rGbzn : VestigeAll_Legendary_TheClepsydranium_StatusEffect
 : yTqnxxls : VestigeAll_Legendary_WhisperedPact_StatusEffect
 : CPzNmovK : VestigeAll_Legendary_WillOnCD_StatusEffect
 : WJWEnNTk : VestigeC01_Legendary_HeatMax_StatusEffect
 : 76rI9Yw7 : VestigeC02_Legendary_Stealth_StatusEffect
 : upHmskKw : VestigeC03_Legendary_APPerAura_StatusEffect
Debug : wphXWrqu : VestigeC04_WebOfControlNoStatBooster_StatusEffect
Web of Control : r2BmzoQA : VestigeC04_WebOfControlStatBooster_StatusEffect
 : dEHm0HPO : VestigeC04_WebOfControl_StatusEffect
Debug : GWMLwY4W : VestigeC05_TemperedMetal_StatusEffect
 : VVVJKy5M : VestigeC07_Legendary_DamageOnFrostbiteDroneHit_StatusEffect
The Allysian Glaciator : 8fffs5I0 : VestigeC07_Legendary_DamageOnFrostbite_Stats_StatusEffect
 : cxeLw68m : VestigeC08_Legendary_ExtraCombo_StatusEffect
 : WxCqo1Cw : VestigeC09_Legendary_VelocityOnDeath_StatusEffect
```