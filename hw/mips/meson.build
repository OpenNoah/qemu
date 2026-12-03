mips_ss = ss.source_set()
mips_ss.add(files('bootloader.c', 'mips_int.c'))
common_ss.add(when: 'CONFIG_FW_CFG_MIPS', if_true: files('fw_cfg.c'))
common_ss.add(when: 'CONFIG_LOONGSON3V', if_true: files('loongson3_bootp.c'))
mips_ss.add(when: 'CONFIG_LOONGSON3V', if_true: files('loongson3_virt.c'))
mips_ss.add(when: 'CONFIG_MALTA', if_true: files('malta.c'))
mips_ss.add(when: 'CONFIG_GGV_AONE', if_true: files('ggv_aone.c'))
mips_ss.add(when: 'CONFIG_BBK_IBOXH2', if_true: files('bbk_iboxh2.c'))
mips_ss.add(when: 'CONFIG_NOAH_NP1380', if_true: files('noah_np1380.c'))
mips_ss.add(when: 'CONFIG_NOAH_NP1501', if_true: files('noah_np1501.c'))
mips_ss.add(when: 'CONFIG_NOAH_NP2150', if_true: files('noah_np2150.c'))
mips_ss.add(when: 'CONFIG_NOAH_NP2300P', if_true: files('noah_np2300p.c'))
mips_ss.add(when: 'CONFIG_NOAH_NP6800', if_true: files('noah_np6800.c'))
mips_ss.add(when: 'CONFIG_NOAH_NP7000', if_true: files('noah_np7000.c'))
mips_ss.add(when: 'CONFIG_IRIVER_D88', if_true: files('iriver_d88.c'))
mips_ss.add(when: 'CONFIG_MIPS_CPS', if_true: files('cps.c'))
mips_ss.add(when: 'CONFIG_INGENIC_JZ4720', if_true: files('ingenic_jz4720.c'))
mips_ss.add(when: 'CONFIG_INGENIC_JZ4740', if_true: files('ingenic_jz4740.c'))
mips_ss.add(when: 'CONFIG_INGENIC_JZ4750', if_true: files('ingenic_jz4750.c'))
mips_ss.add(when: 'CONFIG_INGENIC_JZ4750L', if_true: files('ingenic_jz4750l.c'))
mips_ss.add(when: 'CONFIG_INGENIC_JZ4755', if_true: files('ingenic_jz4755.c'))

if 'CONFIG_TCG' in config_all_accel
mips_ss.add(when: 'CONFIG_JAZZ', if_true: files('jazz.c'))
mips_ss.add(when: 'CONFIG_FULOONG', if_true: files('fuloong2e.c'))
mips_ss.add(when: 'CONFIG_MIPS_BOSTON', if_true: files('boston.c'))
endif

hw_arch += {'mips': mips_ss}
