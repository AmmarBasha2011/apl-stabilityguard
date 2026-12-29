Last updated: 2026-12-08

# مكتبة stabilityguard للغة APL

مكتبة stabilityguard للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `stabilityguard`.

## التثبيت

```
عمار مكتبة تحميل stabilityguard
```

أو من داخل مشروعك:

```apl
استورد stabilityguard
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `stabilityguard`، فلازم تكون متسطبة:

```
pip install stabilityguard
```

## الكلمات اللي بتضيفها

**184 عنصراً عربياً** (الدوال: 176، الثوابت: 8).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ستابيليتيجوارد_بريسيسيون_بريسيسيون_مونيتور_بريسيسيون_مونيتور` | `stabilityguard.precision.precision_monitor.PrecisionMonitor` | دالة |
| `ستابيليتيجوارد_بريسيسيون_بريسيسيون_مونيتور_بريسيسيون_مونيتور_تشيك_وفيرفلو` | `stabilityguard.precision.precision_monitor.PrecisionMonitor.check_overflow` | دالة |
| `ستابيليتيجوارد_بريسيسيون_بريسيسيون_مونيتور_بريسيسيون_مونيتور_تشيك_ونديرفلو` | `stabilityguard.precision.precision_monitor.PrecisionMonitor.check_underflow` | دالة |
| `ستابيليتيجوارد_بريسيسيون_بريسيسيون_مونيتور_بريسيسيون_مونيتور_جلب_إحصاءات` | `stabilityguard.precision.precision_monitor.PrecisionMonitor.get_stats` | دالة |
| `ستابيليتيجوارد_بريسيسيون_بريسيسيون_مونيتور_بريسيسيون_مونيتور_جلب_جرادينت_مدى` | `stabilityguard.precision.precision_monitor.PrecisionMonitor.get_gradient_range` | دالة |
| `ستابيليتيجوارد_بريسيسيون_بريسيسيون_مونيتور_بريسيسيون_مونيتور_حدّث_لوس_سكال` | `stabilityguard.precision.precision_monitor.PrecisionMonitor.update_loss_scale` | دالة |
| `ستابيليتيجوارد_بريسيسيون_بريسيسيون_مونيتور_بريسيسيون_مونيتور_ريسيت` | `stabilityguard.precision.precision_monitor.PrecisionMonitor.reset` | دالة |
| `ستابيليتيجوارد_بريسيسيون_بريسيسيون_مونيتور_بريسيسيون_مونيتور_ريكوميند_بريسيسيون` | `stabilityguard.precision.precision_monitor.PrecisionMonitor.recommend_precision` | دالة |
| `ستابيليتيجوارد_بريسيسيون_بريسيسيون_مونيتور_بريسيسيون_مونيتور_شاولد_سويتش_إلى_بف_16` | `stabilityguard.precision.precision_monitor.PrecisionMonitor.should_switch_to_bf16` | دالة |
| `ستابيليتيجوارد_بريسيسيون_لوس_سكالير_ادابتيف_لوس_سكالير` | `stabilityguard.precision.loss_scaler.AdaptiveLossScaler` | دالة |
| `ستابيليتيجوارد_بريسيسيون_لوس_سكالير_ادابتيف_لوس_سكالير_تشيك_وفيرفلو` | `stabilityguard.precision.loss_scaler.AdaptiveLossScaler.check_overflow` | دالة |
| `ستابيليتيجوارد_بريسيسيون_لوس_سكالير_ادابتيف_لوس_سكالير_جلب_إحصاءات` | `stabilityguard.precision.loss_scaler.AdaptiveLossScaler.get_stats` | دالة |
| `ستابيليتيجوارد_بريسيسيون_لوس_سكالير_ادابتيف_لوس_سكالير_جلب_سكال` | `stabilityguard.precision.loss_scaler.AdaptiveLossScaler.get_scale` | دالة |
| `ستابيليتيجوارد_بريسيسيون_لوس_سكالير_ادابتيف_لوس_سكالير_حالة_قاموس` | `stabilityguard.precision.loss_scaler.AdaptiveLossScaler.state_dict` | دالة |
| `ستابيليتيجوارد_بريسيسيون_لوس_سكالير_ادابتيف_لوس_سكالير_حدّث` | `stabilityguard.precision.loss_scaler.AdaptiveLossScaler.update` | دالة |
| `ستابيليتيجوارد_بريسيسيون_لوس_سكالير_ادابتيف_لوس_سكالير_حمّل_حالة_قاموس` | `stabilityguard.precision.loss_scaler.AdaptiveLossScaler.load_state_dict` | دالة |
| `ستابيليتيجوارد_بريسيسيون_لوس_سكالير_ادابتيف_لوس_سكالير_ريسيت` | `stabilityguard.precision.loss_scaler.AdaptiveLossScaler.reset` | دالة |
| `ستابيليتيجوارد_بريسيسيون_لوس_سكالير_ادابتيف_لوس_سكالير_سكال_لوس` | `stabilityguard.precision.loss_scaler.AdaptiveLossScaler.scale_loss` | دالة |
| `ستابيليتيجوارد_بريسيسيون_لوس_سكالير_ادابتيف_لوس_سكالير_ضبط_سكال` | `stabilityguard.precision.loss_scaler.AdaptiveLossScaler.set_scale` | دالة |
| `ستابيليتيجوارد_بريسيسيون_لوس_سكالير_ادابتيف_لوس_سكالير_ونسكال_جرادينتس` | `stabilityguard.precision.loss_scaler.AdaptiveLossScaler.unscale_gradients` | دالة |
| `ستابيليتيجوارد_بريسيسيون_ميكسيد_بريسيسيون_جوارد_ميكسيد_بريسيسيون_جوارد` | `stabilityguard.precision.mixed_precision_guard.MixedPrecisionGuard` | دالة |
| `ستابيليتيجوارد_بريسيسيون_ميكسيد_بريسيسيون_جوارد_ميكسيد_بريسيسيون_جوارد_تشيك_ستابيليتي` | `stabilityguard.precision.mixed_precision_guard.MixedPrecisionGuard.check_stability` | دالة |
| `ستابيليتيجوارد_بريسيسيون_ميكسيد_بريسيسيون_جوارد_ميكسيد_بريسيسيون_جوارد_جلب_جرادينتس` | `stabilityguard.precision.mixed_precision_guard.MixedPrecisionGuard.get_gradients` | دالة |
| `ستابيليتيجوارد_بريسيسيون_ميكسيد_بريسيسيون_جوارد_ميكسيد_بريسيسيون_جوارد_جلب_كومبريهينسيف_إحصاءات` | `stabilityguard.precision.mixed_precision_guard.MixedPrecisionGuard.get_comprehensive_stats` | دالة |
| `ستابيليتيجوارد_بريسيسيون_ميكسيد_بريسيسيون_جوارد_ميكسيد_بريسيسيون_جوارد_جلب_لوس_سكال` | `stabilityguard.precision.mixed_precision_guard.MixedPrecisionGuard.get_loss_scale` | دالة |
| `ستابيليتيجوارد_بريسيسيون_ميكسيد_بريسيسيون_جوارد_ميكسيد_بريسيسيون_جوارد_حالة_قاموس` | `stabilityguard.precision.mixed_precision_guard.MixedPrecisionGuard.state_dict` | دالة |
| `ستابيليتيجوارد_بريسيسيون_ميكسيد_بريسيسيون_جوارد_ميكسيد_بريسيسيون_جوارد_حدّث` | `stabilityguard.precision.mixed_precision_guard.MixedPrecisionGuard.update` | دالة |
| `ستابيليتيجوارد_بريسيسيون_ميكسيد_بريسيسيون_جوارد_ميكسيد_بريسيسيون_جوارد_حمّل_حالة_قاموس` | `stabilityguard.precision.mixed_precision_guard.MixedPrecisionGuard.load_state_dict` | دالة |
| `ستابيليتيجوارد_بريسيسيون_ميكسيد_بريسيسيون_جوارد_ميكسيد_بريسيسيون_جوارد_ريسيت` | `stabilityguard.precision.mixed_precision_guard.MixedPrecisionGuard.reset` | دالة |
| `ستابيليتيجوارد_بريسيسيون_ميكسيد_بريسيسيون_جوارد_ميكسيد_بريسيسيون_جوارد_سكال_لوس` | `stabilityguard.precision.mixed_precision_guard.MixedPrecisionGuard.scale_loss` | دالة |
| `ستابيليتيجوارد_بريسيسيون_ميكسيد_بريسيسيون_جوارد_ميكسيد_بريسيسيون_جوارد_ونسكال_جرادينتس` | `stabilityguard.precision.mixed_precision_guard.MixedPrecisionGuard.unscale_gradients` | دالة |
| `ستابيليتيجوارد_تسجيل_ادفانسيد_لوجير_ادفانسيد_لوجير` | `stabilityguard.logging.advanced_logger.AdvancedLogger` | دالة |
| `ستابيليتيجوارد_تسجيل_ادفانسيد_لوجير_ادفانسيد_لوجير_جلب_كومبريهينسيف_إحصاءات` | `stabilityguard.logging.advanced_logger.AdvancedLogger.get_comprehensive_stats` | دالة |
| `ستابيليتيجوارد_تسجيل_ادفانسيد_لوجير_ادفانسيد_لوجير_سجل_ستيب` | `stabilityguard.logging.advanced_logger.AdvancedLogger.log_step` | دالة |
| `ستابيليتيجوارد_تسجيل_اكتيفاتيون_إحصاءات_اكتيفاتيون_إحصاءات_لوجير` | `stabilityguard.logging.activation_stats.ActivationStatsLogger` | دالة |
| `ستابيليتيجوارد_تسجيل_اكتيفاتيون_إحصاءات_اكتيفاتيون_إحصاءات_لوجير_احذف_هوكس` | `stabilityguard.logging.activation_stats.ActivationStatsLogger.remove_hooks` | دالة |
| `ستابيليتيجوارد_تسجيل_اكتيفاتيون_إحصاءات_اكتيفاتيون_إحصاءات_لوجير_جلب_إحصاءات` | `stabilityguard.logging.activation_stats.ActivationStatsLogger.get_stats` | دالة |
| `ستابيليتيجوارد_تسجيل_اكتيفاتيون_إحصاءات_اكتيفاتيون_إحصاءات_لوجير_ريجيستير_هوكس` | `stabilityguard.logging.activation_stats.ActivationStatsLogger.register_hooks` | دالة |
| `ستابيليتيجوارد_تسجيل_اكتيفاتيون_إحصاءات_اكتيفاتيون_إحصاءات_لوجير_سجل_اكتيفاتيونس` | `stabilityguard.logging.activation_stats.ActivationStatsLogger.log_activations` | دالة |
| `ستابيليتيجوارد_تسجيل_تشيكبوينت_سكورير_تشيكبوينت_هيلث_سكورير` | `stabilityguard.logging.checkpoint_scorer.CheckpointHealthScorer` | دالة |
| `ستابيليتيجوارد_تسجيل_تشيكبوينت_سكورير_تشيكبوينت_هيلث_سكورير_جلب_إحصاءات` | `stabilityguard.logging.checkpoint_scorer.CheckpointHealthScorer.get_stats` | دالة |
| `ستابيليتيجوارد_تسجيل_تشيكبوينت_سكورير_تشيكبوينت_هيلث_سكورير_سكور_تشيكبوينت` | `stabilityguard.logging.checkpoint_scorer.CheckpointHealthScorer.score_checkpoint` | دالة |
| `ستابيليتيجوارد_تسجيل_جرادينت_فلو_جرادينت_فلو_تراكير` | `stabilityguard.logging.gradient_flow.GradientFlowTracker` | دالة |
| `ستابيليتيجوارد_تسجيل_جرادينت_فلو_جرادينت_فلو_تراكير_تراك_فلو` | `stabilityguard.logging.gradient_flow.GradientFlowTracker.track_flow` | دالة |
| `ستابيليتيجوارد_تسجيل_جرادينت_فلو_جرادينت_فلو_تراكير_جلب_إحصاءات` | `stabilityguard.logging.gradient_flow.GradientFlowTracker.get_stats` | دالة |
| `ستابيليتيجوارد_تسجيل_ويغت_وبداتيس_ويغت_حدّث_تراكير` | `stabilityguard.logging.weight_updates.WeightUpdateTracker` | دالة |
| `ستابيليتيجوارد_تسجيل_ويغت_وبداتيس_ويغت_حدّث_تراكير_تراك_وبداتيس` | `stabilityguard.logging.weight_updates.WeightUpdateTracker.track_updates` | دالة |
| `ستابيليتيجوارد_تسجيل_ويغت_وبداتيس_ويغت_حدّث_تراكير_جلب_إحصاءات` | `stabilityguard.logging.weight_updates.WeightUpdateTracker.get_stats` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_ديبسبيد_جوارد_ديب_سبيد_ستابيليتي_جوارد` | `stabilityguard.distributed.deepspeed_guard.DeepSpeedStabilityGuard` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_ديبسبيد_جوارد_ديب_سبيد_ستابيليتي_جوارد_تشيك_جرادينتس` | `stabilityguard.distributed.deepspeed_guard.DeepSpeedStabilityGuard.check_gradients` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_ديبسبيد_جوارد_ديب_سبيد_ستابيليتي_جوارد_جلب_إحصاءات` | `stabilityguard.distributed.deepspeed_guard.DeepSpeedStabilityGuard.get_stats` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_ديبسبيد_جوارد_ديب_سبيد_ستابيليتي_جوارد_جلب_بيبيلين_باراليل_رانك` | `stabilityguard.distributed.deepspeed_guard.DeepSpeedStabilityGuard.get_pipeline_parallel_rank` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_ديبسبيد_جوارد_ديب_سبيد_ستابيليتي_جوارد_حمّل_تشيكبوينت` | `stabilityguard.distributed.deepspeed_guard.DeepSpeedStabilityGuard.load_checkpoint` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_ديبسبيد_جوارد_ديب_سبيد_ستابيليتي_جوارد_ريسيت` | `stabilityguard.distributed.deepspeed_guard.DeepSpeedStabilityGuard.reset` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_ديبسبيد_جوارد_ديب_سبيد_ستابيليتي_جوارد_ساف_تشيكبوينت` | `stabilityguard.distributed.deepspeed_guard.DeepSpeedStabilityGuard.save_checkpoint` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_ديبسبيد_جوارد_ديب_سبيد_ستابيليتي_جوارد_كومبوت_جراد_نورم` | `stabilityguard.distributed.deepspeed_guard.DeepSpeedStabilityGuard.compute_grad_norm` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_ديبسبيد_جوارد_ديب_سبيد_ستابيليتي_جوارد_هل_جرادينت_اكومولاتيون_باونداري` | `stabilityguard.distributed.deepspeed_guard.DeepSpeedStabilityGuard.is_gradient_accumulation_boundary` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_ديستريبوتيد_وبتيميزير_ديستريبوتيد_جوارديد_وبتيميزير` | `stabilityguard.distributed.distributed_optimizer.DistributedGuardedOptimizer` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_ديستريبوتيد_وبتيميزير_ديستريبوتيد_جوارديد_وبتيميزير_جلب_ديستريبوتيد_إحصاءات` | `stabilityguard.distributed.distributed_optimizer.DistributedGuardedOptimizer.get_distributed_stats` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_ديستريبوتيد_وبتيميزير_ديستريبوتيد_جوارديد_وبتيميزير_ريسيت_ديستريبوتيد_إحصاءات` | `stabilityguard.distributed.distributed_optimizer.DistributedGuardedOptimizer.reset_distributed_stats` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_ديستريبوتيد_وبتيميزير_ديستريبوتيد_جوارديد_وبتيميزير_ستيب` | `stabilityguard.distributed.distributed_optimizer.DistributedGuardedOptimizer.step` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_ديستريبوتيد_وبتيميزير_ديستريبوتيد_جوارديد_وبتيميزير_كوردينات_رولباك` | `stabilityguard.distributed.distributed_optimizer.DistributedGuardedOptimizer.coordinate_rollback` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_سبيك_ديتيكتور_ديستريبوتيد_سبيك_ديتيكتور` | `stabilityguard.distributed.spike_detector.DistributedSpikeDetector` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_سبيك_ديتيكتور_ديستريبوتيد_سبيك_ديتيكتور_برودكاست_ديسيسيون` | `stabilityguard.distributed.spike_detector.DistributedSpikeDetector.broadcast_decision` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_سبيك_ديتيكتور_ديستريبوتيد_سبيك_ديتيكتور_جلب_إحصاءات` | `stabilityguard.distributed.spike_detector.DistributedSpikeDetector.get_stats` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_سبيك_ديتيكتور_ديستريبوتيد_سبيك_ديتيكتور_ديتيكت_ديستريبوتيد_سبيك` | `stabilityguard.distributed.spike_detector.DistributedSpikeDetector.detect_distributed_spike` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_سبيك_ديتيكتور_ديستريبوتيد_سبيك_ديتيكتور_ريسيت` | `stabilityguard.distributed.spike_detector.DistributedSpikeDetector.reset` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_سبيك_ديتيكتور_ديستريبوتيد_سبيك_ديتيكتور_كوردينات_رولباك` | `stabilityguard.distributed.spike_detector.DistributedSpikeDetector.coordinate_rollback` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_سبيك_ديتيكتور_ديستريبوتيد_سبيك_ديتيكتور_كومبوت_جلوبال_جراد_نورم` | `stabilityguard.distributed.spike_detector.DistributedSpikeDetector.compute_global_grad_norm` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_سبيك_ديتيكتور_ديستريبوتيد_سبيك_ديتيكتور_كومبوت_لوكال_جراد_نورم` | `stabilityguard.distributed.spike_detector.DistributedSpikeDetector.compute_local_grad_norm` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_فسدب_جوارد_FSDP_ستابيليتي_جوارد` | `stabilityguard.distributed.fsdp_guard.FSDPStabilityGuard` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_فسدب_جوارد_FSDP_ستابيليتي_جوارد_تشيك_جرادينتس` | `stabilityguard.distributed.fsdp_guard.FSDPStabilityGuard.check_gradients` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_فسدب_جوارد_FSDP_ستابيليتي_جوارد_جلب_إحصاءات` | `stabilityguard.distributed.fsdp_guard.FSDPStabilityGuard.get_stats` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_فسدب_جوارد_FSDP_ستابيليتي_جوارد_حمّل_تشيكبوينت` | `stabilityguard.distributed.fsdp_guard.FSDPStabilityGuard.load_checkpoint` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_فسدب_جوارد_FSDP_ستابيليتي_جوارد_ريسيت` | `stabilityguard.distributed.fsdp_guard.FSDPStabilityGuard.reset` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_فسدب_جوارد_FSDP_ستابيليتي_جوارد_ساف_تشيكبوينت` | `stabilityguard.distributed.fsdp_guard.FSDPStabilityGuard.save_checkpoint` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_فسدب_جوارد_FSDP_ستابيليتي_جوارد_كومبوت_جلوبال_جراد_نورم` | `stabilityguard.distributed.fsdp_guard.FSDPStabilityGuard.compute_global_grad_norm` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_فسدب_جوارد_FSDP_ستابيليتي_جوارد_كومبوت_لوكال_جراد_نورم` | `stabilityguard.distributed.fsdp_guard.FSDPStabilityGuard.compute_local_grad_norm` | دالة |
| `ستابيليتيجوارد_رلهف_بو_راتيو_PPO_راتيو_مونيتور` | `stabilityguard.rlhf.ppo_ratio.PPORatioMonitor` | دالة |
| `ستابيليتيجوارد_رلهف_بو_راتيو_PPO_راتيو_مونيتور_تشيك_راتيو` | `stabilityguard.rlhf.ppo_ratio.PPORatioMonitor.check_ratio` | دالة |
| `ستابيليتيجوارد_رلهف_بو_راتيو_PPO_راتيو_مونيتور_جلب_إحصاءات` | `stabilityguard.rlhf.ppo_ratio.PPORatioMonitor.get_stats` | دالة |
| `ستابيليتيجوارد_رلهف_بو_راتيو_PPO_راتيو_مونيتور_ريسيت` | `stabilityguard.rlhf.ppo_ratio.PPORatioMonitor.reset` | دالة |
| `ستابيليتيجوارد_رلهف_بو_راتيو_PPO_راتيو_مونيتور_كومبوت_راتيو` | `stabilityguard.rlhf.ppo_ratio.PPORatioMonitor.compute_ratio` | دالة |
| `ستابيليتيجوارد_رلهف_بو_راتيو_PPO_راتيو_مونيتور_كومبوت_كليبينج_فريكوينسي` | `stabilityguard.rlhf.ppo_ratio.PPORatioMonitor.compute_clipping_frequency` | دالة |
| `ستابيليتيجوارد_رلهف_بو_راتيو_PPO_راتيو_مونيتور_هل_يكستريم_راتيو` | `stabilityguard.rlhf.ppo_ratio.PPORatioMonitor.is_extreme_ratio` | دالة |
| `ستابيليتيجوارد_رلهف_رلهف_جوارد_RLHF_ستابيليتي_جوارد` | `stabilityguard.rlhf.rlhf_guard.RLHFStabilityGuard` | دالة |
| `ستابيليتيجوارد_رلهف_رلهف_جوارد_RLHF_ستابيليتي_جوارد_ادجوست_كل_بينالتي` | `stabilityguard.rlhf.rlhf_guard.RLHFStabilityGuard.adjust_kl_penalty` | دالة |
| `ستابيليتيجوارد_رلهف_رلهف_جوارد_RLHF_ستابيليتي_جوارد_تشيك_ستابيليتي` | `stabilityguard.rlhf.rlhf_guard.RLHFStabilityGuard.check_stability` | دالة |
| `ستابيليتيجوارد_رلهف_رلهف_جوارد_RLHF_ستابيليتي_جوارد_تشيك_ستيب` | `stabilityguard.rlhf.rlhf_guard.RLHFStabilityGuard.check_step` | دالة |
| `ستابيليتيجوارد_رلهف_رلهف_جوارد_RLHF_ستابيليتي_جوارد_جلب_كل_بينالتي` | `stabilityguard.rlhf.rlhf_guard.RLHFStabilityGuard.get_kl_penalty` | دالة |
| `ستابيليتيجوارد_رلهف_رلهف_جوارد_RLHF_ستابيليتي_جوارد_جلب_كومبريهينسيف_إحصاءات` | `stabilityguard.rlhf.rlhf_guard.RLHFStabilityGuard.get_comprehensive_stats` | دالة |
| `ستابيليتيجوارد_رلهف_رلهف_جوارد_RLHF_ستابيليتي_جوارد_ريسيت_كل` | `stabilityguard.rlhf.rlhf_guard.RLHFStabilityGuard.reset_all` | دالة |
| `ستابيليتيجوارد_رلهف_ريوارد_اطوِ_ريوارد_اطوِ_ديتيكتور` | `stabilityguard.rlhf.reward_collapse.RewardCollapseDetector` | دالة |
| `ستابيليتيجوارد_رلهف_ريوارد_اطوِ_ريوارد_اطوِ_ديتيكتور_جلب_إحصاءات` | `stabilityguard.rlhf.reward_collapse.RewardCollapseDetector.get_stats` | دالة |
| `ستابيليتيجوارد_رلهف_ريوارد_اطوِ_ريوارد_اطوِ_ديتيكتور_ديتيكت_اطوِ` | `stabilityguard.rlhf.reward_collapse.RewardCollapseDetector.detect_collapse` | دالة |
| `ستابيليتيجوارد_رلهف_ريوارد_اطوِ_ريوارد_اطوِ_ديتيكتور_ريسيت` | `stabilityguard.rlhf.reward_collapse.RewardCollapseDetector.reset` | دالة |
| `ستابيليتيجوارد_رلهف_ريوارد_اطوِ_ريوارد_اطوِ_ديتيكتور_كومبوت_جرادينت_نورم` | `stabilityguard.rlhf.reward_collapse.RewardCollapseDetector.compute_gradient_norm` | دالة |
| `ستابيليتيجوارد_رلهف_ريوارد_اطوِ_ريوارد_اطوِ_ديتيكتور_كومبوت_ريوارد_فاريانك` | `stabilityguard.rlhf.reward_collapse.RewardCollapseDetector.compute_reward_variance` | دالة |
| `ستابيليتيجوارد_رلهف_ريوارد_اطوِ_ريوارد_اطوِ_ديتيكتور_كومبوت_ريوارد_ينتروبي` | `stabilityguard.rlhf.reward_collapse.RewardCollapseDetector.compute_reward_entropy` | دالة |
| `ستابيليتيجوارد_رلهف_ريوارد_اطوِ_ريوارد_اطوِ_ديتيكتور_هل_بيمودال` | `stabilityguard.rlhf.reward_collapse.RewardCollapseDetector.is_bimodal` | دالة |
| `ستابيليتيجوارد_رلهف_قيمة_ديفيرجينك_قيمة_ديفيرجينك_مونيتور` | `stabilityguard.rlhf.value_divergence.ValueDivergenceMonitor` | دالة |
| `ستابيليتيجوارد_رلهف_قيمة_ديفيرجينك_قيمة_ديفيرجينك_مونيتور_تشيك_ديفيرجينك` | `stabilityguard.rlhf.value_divergence.ValueDivergenceMonitor.check_divergence` | دالة |
| `ستابيليتيجوارد_رلهف_قيمة_ديفيرجينك_قيمة_ديفيرجينك_مونيتور_جلب_إحصاءات` | `stabilityguard.rlhf.value_divergence.ValueDivergenceMonitor.get_stats` | دالة |
| `ستابيليتيجوارد_رلهف_قيمة_ديفيرجينك_قيمة_ديفيرجينك_مونيتور_ريسيت` | `stabilityguard.rlhf.value_divergence.ValueDivergenceMonitor.reset` | دالة |
| `ستابيليتيجوارد_رلهف_قيمة_ديفيرجينك_قيمة_ديفيرجينك_مونيتور_كومبوت_تد_خطأ` | `stabilityguard.rlhf.value_divergence.ValueDivergenceMonitor.compute_td_error` | دالة |
| `ستابيليتيجوارد_رلهف_قيمة_ديفيرجينك_قيمة_ديفيرجينك_مونيتور_كومبوت_قيمة_خطأ` | `stabilityguard.rlhf.value_divergence.ValueDivergenceMonitor.compute_value_error` | دالة |
| `ستابيليتيجوارد_رلهف_كل_مونيتور_KL_ديفيرجينك_مونيتور` | `stabilityguard.rlhf.kl_monitor.KLDivergenceMonitor` | دالة |
| `ستابيليتيجوارد_رلهف_كل_مونيتور_KL_ديفيرجينك_مونيتور_جلب_إحصاءات` | `stabilityguard.rlhf.kl_monitor.KLDivergenceMonitor.get_statistics` | دالة |
| `ستابيليتيجوارد_رلهف_كل_مونيتور_KL_ديفيرجينك_مونيتور_حدّث_بينالتي` | `stabilityguard.rlhf.kl_monitor.KLDivergenceMonitor.update_penalty` | دالة |
| `ستابيليتيجوارد_رلهف_كل_مونيتور_KL_ديفيرجينك_مونيتور_ريسيت` | `stabilityguard.rlhf.kl_monitor.KLDivergenceMonitor.reset` | دالة |
| `ستابيليتيجوارد_رلهف_كل_مونيتور_KL_ديفيرجينك_مونيتور_كومبوت_كل` | `stabilityguard.rlhf.kl_monitor.KLDivergenceMonitor.compute_kl` | دالة |
| `ستابيليتيجوارد_كور_اكتيونس_جرادينت_سبيك_خطأ` | `stabilityguard.core.actions.GradientSpikeError` | دالة |
| `ستابيليتيجوارد_كور_اكتيونس_جلب_اكتيون` | `stabilityguard.core.actions.get_action` | دالة |
| `ستابيليتيجوارد_كور_اكتيونس_رولباك_اكتيون` | `stabilityguard.core.actions.RollbackAction` | دالة |
| `ستابيليتيجوارد_كور_اكتيونس_رولباك_اكتيون_ساف_تشيكبوينت` | `stabilityguard.core.actions.RollbackAction.save_checkpoint` | دالة |
| `ستابيليتيجوارد_كور_اكتيونس_رولباك_اكتيون_يكسيكوت` | `stabilityguard.core.actions.RollbackAction.execute` | دالة |
| `ستابيليتيجوارد_كور_اكتيونس_ريس_اكتيون` | `stabilityguard.core.actions.RaiseAction` | دالة |
| `ستابيليتيجوارد_كور_اكتيونس_ريس_اكتيون_يكسيكوت` | `stabilityguard.core.actions.RaiseAction.execute` | دالة |
| `ستابيليتيجوارد_كور_اكتيونس_سكيب_اكتيون` | `stabilityguard.core.actions.SkipAction` | دالة |
| `ستابيليتيجوارد_كور_اكتيونس_سكيب_اكتيون_يكسيكوت` | `stabilityguard.core.actions.SkipAction.execute` | دالة |
| `ستابيليتيجوارد_كور_اوتو_كاليبراتيون_اوتو_كاليبراتور` | `stabilityguard.core.auto_calibration.AutoCalibrator` | دالة |
| `ستابيليتيجوارد_كور_اوتو_كاليبراتيون_اوتو_كاليبراتور_أضف_سامبليس` | `stabilityguard.core.auto_calibration.AutoCalibrator.add_samples` | دالة |
| `ستابيليتيجوارد_كور_اوتو_كاليبراتيون_اوتو_كاليبراتور_جلب_إحصاءات` | `stabilityguard.core.auto_calibration.AutoCalibrator.get_statistics` | دالة |
| `ستابيليتيجوارد_كور_اوتو_كاليبراتيون_اوتو_كاليبراتور_جلب_ثريشولد` | `stabilityguard.core.auto_calibration.AutoCalibrator.get_threshold` | دالة |
| `ستابيليتيجوارد_كور_اوتو_كاليبراتيون_اوتو_كاليبراتور_ريسيت` | `stabilityguard.core.auto_calibration.AutoCalibrator.reset` | دالة |
| `ستابيليتيجوارد_كور_جوارديد_وبتيميزير_جوارديد_وبتيميزير` | `stabilityguard.core.guarded_optimizer.GuardedOptimizer` | دالة |
| `ستابيليتيجوارد_كور_جوارديد_وبتيميزير_جوارديد_وبتيميزير_أغلق` | `stabilityguard.core.guarded_optimizer.GuardedOptimizer.close` | دالة |
| `ستابيليتيجوارد_كور_جوارديد_وبتيميزير_جوارديد_وبتيميزير_حالة_قاموس` | `stabilityguard.core.guarded_optimizer.GuardedOptimizer.state_dict` | دالة |
| `ستابيليتيجوارد_كور_جوارديد_وبتيميزير_جوارديد_وبتيميزير_حمّل_حالة_قاموس` | `stabilityguard.core.guarded_optimizer.GuardedOptimizer.load_state_dict` | دالة |
| `ستابيليتيجوارد_كور_جوارديد_وبتيميزير_جوارديد_وبتيميزير_زيرو_جراد` | `stabilityguard.core.guarded_optimizer.GuardedOptimizer.zero_grad` | دالة |
| `ستابيليتيجوارد_كور_جوارديد_وبتيميزير_جوارديد_وبتيميزير_ستيب` | `stabilityguard.core.guarded_optimizer.GuardedOptimizer.step` | دالة |
| `ستابيليتيجوارد_كور_سبام_وبتيميزير_SPAM_وبتيميزير` | `stabilityguard.core.spam_optimizer.SPAMOptimizer` | دالة |
| `ستابيليتيجوارد_كور_سبام_وبتيميزير_SPAM_وبتيميزير_جلب_إحصاءات` | `stabilityguard.core.spam_optimizer.SPAMOptimizer.get_statistics` | دالة |
| `ستابيليتيجوارد_كور_سبام_وبتيميزير_SPAM_وبتيميزير_ستيب_ريكوفيري` | `stabilityguard.core.spam_optimizer.SPAMOptimizer.step_recovery` | دالة |
| `ستابيليتيجوارد_كور_سبام_وبتيميزير_SPAM_وبتيميزير_هاندل_سبيك` | `stabilityguard.core.spam_optimizer.SPAMOptimizer.handle_spike` | دالة |
| `ستابيليتيجوارد_كور_سبيك_ديتيكتور_سبيك_ديتيكتور` | `stabilityguard.core.spike_detector.SpikeDetector` | دالة |
| `ستابيليتيجوارد_كور_سبيك_ديتيكتور_سبيك_ديتيكتور_تشيك` | `stabilityguard.core.spike_detector.SpikeDetector.check` | دالة |
| `ستابيليتيجوارد_كور_سبيك_ديتيكتور_سبيك_ديتيكتور_ريسيت` | `stabilityguard.core.spike_detector.SpikeDetector.reset` | دالة |
| `ستابيليتيجوارد_كور_سبيك_ديتيكتور_سبيك_معلومات` | `stabilityguard.core.spike_detector.SpikeInfo` | دالة |
| `ستابيليتيجوارد_كور_سنابشوت_جرادينت_سنابشوت` | `stabilityguard.core.snapshot.GradientSnapshot` | دالة |
| `ستابيليتيجوارد_كور_سنابشوت_جرادينت_سنابشوت_إلى_قاموس` | `stabilityguard.core.snapshot.GradientSnapshot.to_dict` | دالة |
| `ستابيليتيجوارد_كور_سنابشوت_سبيك_ريبورت` | `stabilityguard.core.snapshot.SpikeReport` | دالة |
| `ستابيليتيجوارد_كور_سنابشوت_سبيك_ريبورت_إلى_قاموس` | `stabilityguard.core.snapshot.SpikeReport.to_dict` | دالة |
| `ستابيليتيجوارد_كور_سنابشوت_سبيك_ريبورت_كومبوت_موديل_هاش` | `stabilityguard.core.snapshot.SpikeReport.compute_model_hash` | دالة |
| `ستابيليتيجوارد_كور_هوكس_جرادينت_هوك_ماناجير` | `stabilityguard.core.hooks.GradientHookManager` | دالة |
| `ستابيليتيجوارد_كور_هوكس_جرادينت_هوك_ماناجير_اتاتش` | `stabilityguard.core.hooks.GradientHookManager.attach` | دالة |
| `ستابيليتيجوارد_كور_هوكس_جرادينت_هوك_ماناجير_ديتاتش` | `stabilityguard.core.hooks.GradientHookManager.detach` | دالة |
| `ستابيليتيجوارد_كور_هوكس_جرادينت_هوك_ماناجير_كوليكت` | `stabilityguard.core.hooks.GradientHookManager.collect` | دالة |
| `ستابيليتيجوارد_كور_هيلين_كليبير_هيلين_كليبير` | `stabilityguard.core.helene_clipper.HELENEClipper` | دالة |
| `ستابيليتيجوارد_كور_هيلين_كليبير_هيلين_كليبير_جلب_إحصاءات` | `stabilityguard.core.helene_clipper.HELENEClipper.get_statistics` | دالة |
| `ستابيليتيجوارد_كور_هيلين_كليبير_هيلين_كليبير_جلب_كليب_قيم` | `stabilityguard.core.helene_clipper.HELENEClipper.get_clip_values` | دالة |
| `ستابيليتيجوارد_كور_هيلين_كليبير_هيلين_كليبير_جلب_كونديتيونينج_يستيماتيس` | `stabilityguard.core.helene_clipper.HELENEClipper.get_conditioning_estimates` | دالة |
| `ستابيليتيجوارد_كور_هيلين_كليبير_هيلين_كليبير_ضبط_أساس_كليب` | `stabilityguard.core.helene_clipper.HELENEClipper.set_base_clip` | دالة |
| `ستابيليتيجوارد_كور_هيلين_كليبير_هيلين_كليبير_كليب_جرادينتس` | `stabilityguard.core.helene_clipper.HELENEClipper.clip_gradients` | دالة |
| `ستابيليتيجوارد_كور_يدج_من_ستابيليتي_يدج_من_ستابيليتي_ديتيكتور` | `stabilityguard.core.edge_of_stability.EdgeOfStabilityDetector` | دالة |
| `ستابيليتيجوارد_كور_يدج_من_ستابيليتي_يدج_من_ستابيليتي_ديتيكتور_تشيك_ستابيليتي` | `stabilityguard.core.edge_of_stability.EdgeOfStabilityDetector.check_stability` | دالة |
| `ستابيليتيجوارد_كور_يدج_من_ستابيليتي_يدج_من_ستابيليتي_ديتيكتور_جلب_إحصاءات` | `stabilityguard.core.edge_of_stability.EdgeOfStabilityDetector.get_statistics` | دالة |
| `ستابيليتيجوارد_كور_يدج_من_ستابيليتي_يدج_من_ستابيليتي_ديتيكتور_ريكوميند_ليرنينج_معدل` | `stabilityguard.core.edge_of_stability.EdgeOfStabilityDetector.recommend_learning_rate` | دالة |
| `ستابيليتيجوارد_كور_يدج_من_ستابيليتي_يدج_من_ستابيليتي_ديتيكتور_كومبوت_شاربنيس` | `stabilityguard.core.edge_of_stability.EdgeOfStabilityDetector.compute_sharpness` | دالة |
| `ستابيليتيجوارد_كور_يدج_من_ستابيليتي_يدج_من_ستابيليتي_ديتيكتور_يستيمات_لامبدا_أقصى` | `stabilityguard.core.edge_of_stability.EdgeOfStabilityDetector.estimate_lambda_max` | دالة |
| `ستابيليتيجوارد_وتيلس_تسجيل_سبيك_لوجير` | `stabilityguard.utils.logging.SpikeLogger` | دالة |
| `ستابيليتيجوارد_وتيلس_تسجيل_سبيك_لوجير_سجل_سبيك` | `stabilityguard.utils.logging.SpikeLogger.log_spike` | دالة |
| `ستابيليتيجوارد_وتيلس_تسجيل_سبيك_لوجير_سجل_سوماري` | `stabilityguard.utils.logging.SpikeLogger.log_summary` | دالة |
| `ستابيليتيجوارد_وتيلس_موديل_وتيلس_جلب_كل_ناميد_مودوليس` | `stabilityguard.utils.model_utils.get_all_named_modules` | دالة |
| `ستابيليتيجوارد_وتيلس_موديل_وتيلس_جلب_ليف_مودوليس` | `stabilityguard.utils.model_utils.get_leaf_modules` | دالة |
| `ستابيليتيجوارد_وتيلس_موديل_وتيلس_عدد_باراميتيرس` | `stabilityguard.utils.model_utils.count_parameters` | دالة |
| `ستابيليتيجوارد_وتيلس_موديل_وتيلس_كومبوت_موديل_هاش` | `stabilityguard.utils.model_utils.compute_model_hash` | دالة |
| `ستابيليتيجوارد_ينتيجراتيونس_ملفلو_M_لفلو_بريدج` | `stabilityguard.integrations.mlflow.MLflowBridge` | دالة |
| `ستابيليتيجوارد_ينتيجراتيونس_ملفلو_M_لفلو_بريدج_سجل_سبيك_ريبورت` | `stabilityguard.integrations.mlflow.MLflowBridge.log_spike_report` | دالة |
| `ستابيليتيجوارد_ينتيجراتيونس_ملفلو_M_لفلو_بريدج_سجل_سنابشوت` | `stabilityguard.integrations.mlflow.MLflowBridge.log_snapshot` | دالة |
| `ستابيليتيجوارد_ينتيجراتيونس_هوجينجفاك_ستابيليتي_جوارد_رد_نداء` | `stabilityguard.integrations.huggingface.StabilityGuardCallback` | دالة |
| `ستابيليتيجوارد_ينتيجراتيونس_هوجينجفاك_ستابيليتي_جوارد_رد_نداء_عند_ترين_بداية` | `stabilityguard.integrations.huggingface.StabilityGuardCallback.on_train_begin` | دالة |
| `ستابيليتيجوارد_ينتيجراتيونس_هوجينجفاك_ستابيليتي_جوارد_رد_نداء_عند_ترين_نهاية` | `stabilityguard.integrations.huggingface.StabilityGuardCallback.on_train_end` | دالة |
| `ستابيليتيجوارد_ينتيجراتيونس_واندب_واند_B_بريدج` | `stabilityguard.integrations.wandb.WandBBridge` | دالة |
| `ستابيليتيجوارد_ينتيجراتيونس_واندب_واند_B_بريدج_سجل_سبيك_ريبورت` | `stabilityguard.integrations.wandb.WandBBridge.log_spike_report` | دالة |
| `ستابيليتيجوارد_ينتيجراتيونس_واندب_واند_B_بريدج_سجل_سنابشوت` | `stabilityguard.integrations.wandb.WandBBridge.log_snapshot` | دالة |
| `ستابيليتيجوارد_ديستريبوتيد_ديبسبيد_جوارد_ديبسبيد_افيلابل` | `stabilityguard.distributed.deepspeed_guard.DEEPSPEED_AVAILABLE` | ثابت |
| `ستابيليتيجوارد_ديستريبوتيد_فسدب_جوارد_FSDP_افيلابل` | `stabilityguard.distributed.fsdp_guard.FSDP_AVAILABLE` | ثابت |
| `ستابيليتيجوارد_كور_سبيك_ديتيكتور_MIN_سيجنيفيكانت_NORM` | `stabilityguard.core.spike_detector.MIN_SIGNIFICANT_NORM` | ثابت |
| `ستابيليتيجوارد_كور_سبيك_ديتيكتور_يبسيلون_NORM` | `stabilityguard.core.spike_detector.EPSILON_NORM` | ثابت |
| `ستابيليتيجوارد_كور_سبيك_ديتيكتور_يبسيلون_باسيلين` | `stabilityguard.core.spike_detector.EPSILON_BASELINE` | ثابت |
| `ستابيليتيجوارد_كور_يدج_من_ستابيليتي_يبسيلون_HV_NORM` | `stabilityguard.core.edge_of_stability.EPSILON_HV_NORM` | ثابت |
| `ستابيليتيجوارد_ينتيجراتيونس_ملفلو_M_لفلو_بريدج_ميتريكس_بريفيكس` | `stabilityguard.integrations.mlflow.MLflowBridge.METRICS_PREFIX` | ثابت |
| `ستابيليتيجوارد_ينتيجراتيونس_واندب_واند_B_بريدج_ميتريكس_بريفيكس` | `stabilityguard.integrations.wandb.WandBBridge.METRICS_PREFIX` | ثابت |
