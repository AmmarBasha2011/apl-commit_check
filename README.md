Last updated: 2026-12-06

# مكتبة commit_check للغة APL

مكتبة commit_check للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `commit_check`.

## التثبيت

```
عمار مكتبة تحميل commit_check
```

أو من داخل مشروعك:

```apl
استورد commit_check
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `commit_check`، فلازم تكون متسطبة:

```
pip install commit-check
```

## الكلمات اللي بتضيفها

**245 عنصراً عربياً** (الدوال: 183، الثوابت: 62).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `كوميت_تشيك_إعداد_إعداد_خطأ` | `commit_check.config.ConfigError` | دالة |
| `كوميت_تشيك_إعداد_جد_إعداد_مسار` | `commit_check.config.find_config_path` | دالة |
| `كوميت_تشيك_إعداد_حمّل_إعداد` | `commit_check.config.load_config` | دالة |
| `كوميت_تشيك_إعداد_ديب_ميرج` | `commit_check.config.deep_merge` | دالة |
| `كوميت_تشيك_إعداد_ريبورت_نوتيك` | `commit_check.config.report_notice` | دالة |
| `كوميت_تشيك_إعداد_ميرجير_إعداد_ميرجير` | `commit_check.config_merger.ConfigMerger` | دالة |
| `كوميت_تشيك_إعداد_ميرجير_إعداد_ميرجير_بارس_كلي_ارجس` | `commit_check.config_merger.ConfigMerger.parse_cli_args` | دالة |
| `كوميت_تشيك_إعداد_ميرجير_إعداد_ميرجير_بارس_ينف_فارس` | `commit_check.config_merger.ConfigMerger.parse_env_vars` | دالة |
| `كوميت_تشيك_إعداد_ميرجير_إعداد_ميرجير_فروم_كل_ساورسيس` | `commit_check.config_merger.ConfigMerger.from_all_sources` | دالة |
| `كوميت_تشيك_إعداد_ميرجير_بارس_صحيح` | `commit_check.config_merger.parse_int` | دالة |
| `كوميت_تشيك_إعداد_ميرجير_بارس_قائمة` | `commit_check.config_merger.parse_list` | دالة |
| `كوميت_تشيك_إعداد_ميرجير_بارس_منطقي` | `commit_check.config_merger.parse_bool` | دالة |
| `كوميت_تشيك_إعداد_ميرجير_جلب_افتراضي_إعداد` | `commit_check.config_merger.get_default_config` | دالة |
| `كوميت_تشيك_إعداد_ميرجير_ونكنون_سيتينج_وارنينجس` | `commit_check.config_merger.unknown_setting_warnings` | دالة |
| `كوميت_تشيك_ابي_فاليدات_اوثور` | `commit_check.api.validate_author` | دالة |
| `كوميت_تشيك_ابي_فاليدات_برانتش` | `commit_check.api.validate_branch` | دالة |
| `كوميت_تشيك_ابي_فاليدات_بوش` | `commit_check.api.validate_push` | دالة |
| `كوميت_تشيك_ابي_فاليدات_تاج` | `commit_check.api.validate_tag` | دالة |
| `كوميت_تشيك_ابي_فاليدات_كل` | `commit_check.api.validate_all` | دالة |
| `كوميت_تشيك_ابي_فاليدات_ميساج` | `commit_check.api.validate_message` | دالة |
| `كوميت_تشيك_اجينت_إعداد_اجينت_سيتينج` | `commit_check.agent_config.AgentSetting` | دالة |
| `كوميت_تشيك_اجينت_إعداد_اجينت_سيتينج_ريدس` | `commit_check.agent_config.AgentSetting.reads` | دالة |
| `كوميت_تشيك_اجينت_إعداد_بارس_كاتالوج` | `commit_check.agent_config.parse_catalog` | دالة |
| `كوميت_تشيك_اجينت_إعداد_جد_سيتينجس` | `commit_check.agent_config.find_settings` | دالة |
| `كوميت_تشيك_اجينت_إعداد_فيندينج` | `commit_check.agent_config.Finding` | دالة |
| `كوميت_تشيك_اجينت_إعداد_كاتالوج_خطأ` | `commit_check.agent_config.CatalogError` | دالة |
| `كوميت_تشيك_اجينت_إعداد_هل_الويد` | `commit_check.agent_config.is_allowed` | دالة |
| `كوميت_تشيك_رول_بويلدير_رول_بويلدير` | `commit_check.rule_builder.RuleBuilder` | دالة |
| `كوميت_تشيك_رول_بويلدير_رول_بويلدير_بويلد_كل_روليس` | `commit_check.rule_builder.RuleBuilder.build_all_rules` | دالة |
| `كوميت_تشيك_رول_بويلدير_فاليداتيون_رول` | `commit_check.rule_builder.ValidationRule` | دالة |
| `كوميت_تشيك_رول_بويلدير_فاليداتيون_رول_إلى_قاموس` | `commit_check.rule_builder.ValidationRule.to_dict` | دالة |
| `كوميت_تشيك_روليس_كاتالوج_ديسبلي_اسم` | `commit_check.rules_catalog.display_name` | دالة |
| `كوميت_تشيك_روليس_كاتالوج_رول_كاتالوج_ينتري` | `commit_check.rules_catalog.RuleCatalogEntry` | دالة |
| `كوميت_تشيك_سوبورتس_كولور` | `commit_check.supports_color` | دالة |
| `كوميت_تشيك_سي_إيقاف` | `commit_check.ci.Stop` | دالة |
| `كوميت_تشيك_سي_اقرأ_سيتينجس` | `commit_check.ci.read_settings` | دالة |
| `كوميت_تشيك_سي_بارس_منطقي` | `commit_check.ci.parse_bool` | دالة |
| `كوميت_تشيك_سي_بريبار_تارجيت` | `commit_check.ci.prepare_target` | دالة |
| `كوميت_تشيك_سي_بيتبوكيت_بول_ريكويست` | `commit_check.ci.bitbucket_pull_request` | دالة |
| `كوميت_تشيك_سي_جد_ريكويست` | `commit_check.ci.find_request` | دالة |
| `كوميت_تشيك_سي_جوب` | `commit_check.ci.Job` | دالة |
| `كوميت_تشيك_سي_جوب_إيقاف` | `commit_check.ci.Job.stop` | دالة |
| `كوميت_تشيك_سي_جوب_تشيك` | `commit_check.ci.Job.check` | دالة |
| `كوميت_تشيك_سي_جوب_تشيك_برانتش` | `commit_check.ci.Job.check_branch` | دالة |
| `كوميت_تشيك_سي_جوب_تشيك_تيتل` | `commit_check.ci.Job.check_title` | دالة |
| `كوميت_تشيك_سي_جوب_تشيك_ديسكريبتيون` | `commit_check.ci.Job.check_description` | دالة |
| `كوميت_تشيك_سي_جوب_تشيك_كوميتس` | `commit_check.ci.Job.check_commits` | دالة |
| `كوميت_تشيك_سي_جوب_ريكويست_نص` | `commit_check.ci.Job.request_text` | دالة |
| `كوميت_تشيك_سي_جوب_شغّل` | `commit_check.ci.Job.run` | دالة |
| `كوميت_تشيك_سي_جوب_شغّل_فور` | `commit_check.ci.Job.run_for` | دالة |
| `كوميت_تشيك_سي_جوب_شغّل_ويثاوت_ريكويست` | `commit_check.ci.Job.run_without_request` | دالة |
| `كوميت_تشيك_سي_جيت` | `commit_check.ci.git` | دالة |
| `كوميت_تشيك_سي_ديسكريبتيون_روليس` | `commit_check.ci.description_rules` | دالة |
| `كوميت_تشيك_سي_ريباس_تشيك_هل_عند` | `commit_check.ci.rebase_check_is_on` | دالة |
| `كوميت_تشيك_سي_ريسولف_كوميت` | `commit_check.ci.resolve_commit` | دالة |
| `كوميت_تشيك_سي_ريكويست` | `commit_check.ci.Request` | دالة |
| `كوميت_تشيك_سي_ريكويست_كوميتس` | `commit_check.ci.request_commits` | دالة |
| `كوميت_تشيك_سي_سوبجيكت_من` | `commit_check.ci.subject_of` | دالة |
| `كوميت_تشيك_سي_شالو_نهاية` | `commit_check.ci.shallow_ends` | دالة |
| `كوميت_تشيك_سي_شالو_هينت` | `commit_check.ci.shallow_hint` | دالة |
| `كوميت_تشيك_سي_مين` | `commit_check.ci.main` | دالة |
| `كوميت_تشيك_سي_نو_ريديريكت` | `commit_check.ci.NoRedirect` | دالة |
| `كوميت_تشيك_سي_نو_ريديريكت_ريديريكت_ريكويست` | `commit_check.ci.NoRedirect.redirect_request` | دالة |
| `كوميت_تشيك_سي_هل_انسيستور` | `commit_check.ci.is_ancestor` | دالة |
| `كوميت_تشيك_سي_ونميت_روليس` | `commit_check.ci.unmet_rules` | دالة |
| `كوميت_تشيك_فيكسيس_ألحق_تريلير` | `commit_check.fixes.append_trailer` | دالة |
| `كوميت_تشيك_فيكسيس_ريوريت_أسطر` | `commit_check.fixes.rewrite_lines` | دالة |
| `كوميت_تشيك_فيكسيس_ستريب_أسطر_كونتينينج` | `commit_check.fixes.strip_lines_containing` | دالة |
| `كوميت_تشيك_فيكسيس_سيجنوف_تريلير` | `commit_check.fixes.signoff_trailer` | دالة |
| `كوميت_تشيك_فيكسيس_فيكس_برانتش_نوع` | `commit_check.fixes.fix_branch_type` | دالة |
| `كوميت_تشيك_فيكسيس_فيكس_سوبجيكت_كاس` | `commit_check.fixes.fix_subject_case` | دالة |
| `كوميت_تشيك_فيكسيس_فيكس_كونفينتيونال_هيدير` | `commit_check.fixes.fix_conventional_header` | دالة |
| `كوميت_تشيك_فيكسيس_فيكس_ويب` | `commit_check.fixes.fix_wip` | دالة |
| `كوميت_تشيك_مين_ستدين_ريدير` | `commit_check.main.StdinReader` | دالة |
| `كوميت_تشيك_مين_ستدين_ريدير_اقرأ_بيبيد_ينبوت` | `commit_check.main.StdinReader.read_piped_input` | دالة |
| `كوميت_تشيك_مين_مين` | `commit_check.main.main` | دالة |
| `كوميت_تشيك_وتيل_اقرأ_كوميت_ميساج_ملف` | `commit_check.util.read_commit_message_file` | دالة |
| `كوميت_تشيك_وتيل_بارس_حجم` | `commit_check.util.parse_size` | دالة |
| `كوميت_تشيك_وتيل_برينت_خطأ_ميساج` | `commit_check.util.print_error_message` | دالة |
| `كوميت_تشيك_وتيل_برينت_سوجيستيون` | `commit_check.util.print_suggestion` | دالة |
| `كوميت_تشيك_وتيل_برينت_كوتيد_ميساج` | `commit_check.util.print_quoted_message` | دالة |
| `كوميت_تشيك_وتيل_برينتابل` | `commit_check.util.printable` | دالة |
| `كوميت_تشيك_وتيل_تراك_برينت_استدعاء` | `commit_check.util.track_print_call` | دالة |
| `كوميت_تشيك_وتيل_جلب_برانتش_اسم` | `commit_check.util.get_branch_name` | دالة |
| `كوميت_تشيك_وتيل_جلب_بوش_كوميتس` | `commit_check.util.get_push_commits` | دالة |
| `كوميت_تشيك_وتيل_جلب_بيندينج_اوثور_يدينتيتي` | `commit_check.util.get_pending_author_identity` | دالة |
| `كوميت_تشيك_وتيل_جلب_تاجس_عند` | `commit_check.util.get_tags_at` | دالة |
| `كوميت_تشيك_وتيل_جلب_جيت_إعداد_قيمة` | `commit_check.util.get_git_config_value` | دالة |
| `كوميت_تشيك_وتيل_جلب_جيت_ريموتيس` | `commit_check.util.get_git_remotes` | دالة |
| `كوميت_تشيك_وتيل_جلب_جيت_وسير_يدينتيتي` | `commit_check.util.get_git_user_identity` | دالة |
| `كوميت_تشيك_وتيل_جلب_ريموت_برانتش_شا` | `commit_check.util.get_remote_branch_sha` | دالة |
| `كوميت_تشيك_وتيل_جلب_كوميت_اوثور_يدينتيتي` | `commit_check.util.get_commit_author_identity` | دالة |
| `كوميت_تشيك_وتيل_جلب_كوميت_فيليس` | `commit_check.util.get_commit_files` | دالة |
| `كوميت_تشيك_وتيل_جلب_كوميت_معلومات` | `commit_check.util.get_commit_info` | دالة |
| `كوميت_تشيك_وتيل_جلب_ملف_نص` | `commit_check.util.get_file_text` | دالة |
| `كوميت_تشيك_وتيل_جلب_وبستريم_برانتش` | `commit_check.util.get_upstream_branch` | دالة |
| `كوميت_تشيك_وتيل_جلب_وبستريم_ريموت_شا` | `commit_check.util.get_upstream_remote_sha` | دالة |
| `كوميت_تشيك_وتيل_جيت_ريبوسيتوري_خطأ` | `commit_check.util.git_repository_error` | دالة |
| `كوميت_تشيك_وتيل_جيت_ريف_بارس_فيريفي` | `commit_check.util.git_rev_parse_verify` | دالة |
| `كوميت_تشيك_وتيل_جيت_ميرج_أساس` | `commit_check.util.git_merge_base` | دالة |
| `كوميت_تشيك_وتيل_ريجيكتيون_هيدلين` | `commit_check.util.rejection_headline` | دالة |
| `كوميت_تشيك_وتيل_سوبورتس_هيبيرلينكس` | `commit_check.util.supports_hyperlinks` | دالة |
| `كوميت_تشيك_وتيل_سي_ساورك_كوميت` | `commit_check.util.ci_source_commit` | دالة |
| `كوميت_تشيك_وتيل_فورمات_حجم` | `commit_check.util.format_size` | دالة |
| `كوميت_تشيك_وتيل_فيتش_ريموت_ريف` | `commit_check.util.fetch_remote_ref` | دالة |
| `كوميت_تشيك_وتيل_فيتش_وبستريم_ريف` | `commit_check.util.fetch_upstream_ref` | دالة |
| `كوميت_تشيك_وتيل_قسّم_ميساج_كومينتس` | `commit_check.util.split_message_comments` | دالة |
| `كوميت_تشيك_وتيل_كمد_اوتبوت` | `commit_check.util.cmd_output` | دالة |
| `كوميت_تشيك_وتيل_هيبيرلينك` | `commit_check.util.hyperlink` | دالة |
| `كوميت_تشيك_وتيل_يملك_كوميتس` | `commit_check.util.has_commits` | دالة |
| `كوميت_تشيك_ي_بوليسي_اناليز` | `commit_check.ai_policy.analyze` | دالة |
| `كوميت_تشيك_ي_بوليسي_بروبوس_فيكس` | `commit_check.ai_policy.propose_fix` | دالة |
| `كوميت_تشيك_ي_بوليسي_ديسكلوسور` | `commit_check.ai_policy.Disclosure` | دالة |
| `كوميت_تشيك_ي_بوليسي_ي_بوليسي_ريبورت` | `commit_check.ai_policy.AiPolicyReport` | دالة |
| `كوميت_تشيك_ي_سيجناتوريس_بيانات_كنون_ي_تول` | `commit_check.ai_signatures_data.KnownAiTool` | دالة |
| `كوميت_تشيك_ي_سيجناتوريس_بيانات_كنون_ي_تول_اسم_باتيرن` | `commit_check.ai_signatures_data.KnownAiTool.name_pattern` | دالة |
| `كوميت_تشيك_ي_سيجناتوريس_بيانات_ي_سيجناتور_باتيرن` | `commit_check.ai_signatures_data.AiSignaturePattern` | دالة |
| `كوميت_تشيك_ي_سيجناتوريس_بيانات_ي_سيجناتور_باتيرن_ريجيكس` | `commit_check.ai_signatures_data.AiSignaturePattern.regex` | دالة |
| `كوميت_تشيك_ي_سيجناتوريس_تول_ناميد_ين` | `commit_check.ai_signatures.tool_named_in` | دالة |
| `كوميت_تشيك_ي_سيجناتوريس_جد_تريليرس` | `commit_check.ai_signatures.find_trailers` | دالة |
| `كوميت_تشيك_ي_سيجناتوريس_ديتيكت_ي_اوثور` | `commit_check.ai_signatures.detect_ai_author` | دالة |
| `كوميت_تشيك_ي_سيجناتوريس_ديتيكت_ي_سيجناتوريس` | `commit_check.ai_signatures.detect_ai_signatures` | دالة |
| `كوميت_تشيك_ي_سيجناتوريس_هل_لاشيء_ديسكلوسور` | `commit_check.ai_signatures.is_none_disclosure` | دالة |
| `كوميت_تشيك_ي_سيجناتوريس_يملك_ي_سيجناتور` | `commit_check.ai_signatures.has_ai_signature` | دالة |
| `كوميت_تشيك_ينجين_أساس_فاليداتور` | `commit_check.engine.BaseValidator` | دالة |
| `كوميت_تشيك_ينجين_أساس_فاليداتور_فاليدات` | `commit_check.engine.BaseValidator.validate` | دالة |
| `كوميت_تشيك_ينجين_اجينت_إعداد_فاليداتور` | `commit_check.engine.AgentConfigValidator` | دالة |
| `كوميت_تشيك_ينجين_اجينت_إعداد_فاليداتور_فاليدات` | `commit_check.engine.AgentConfigValidator.validate` | دالة |
| `كوميت_تشيك_ينجين_اوثور_فاليداتور` | `commit_check.engine.AuthorValidator` | دالة |
| `كوميت_تشيك_ينجين_اوثور_فاليداتور_فاليدات` | `commit_check.engine.AuthorValidator.validate` | دالة |
| `كوميت_تشيك_ينجين_برانتش_فاليداتور` | `commit_check.engine.BranchValidator` | دالة |
| `كوميت_تشيك_ينجين_برانتش_فاليداتور_فاليدات` | `commit_check.engine.BranchValidator.validate` | دالة |
| `كوميت_تشيك_ينجين_بودي_سطر_طول_فاليداتور` | `commit_check.engine.BodyLineLengthValidator` | دالة |
| `كوميت_تشيك_ينجين_بودي_سطر_طول_فاليداتور_فاليدات` | `commit_check.engine.BodyLineLengthValidator.validate` | دالة |
| `كوميت_تشيك_ينجين_بودي_فاليداتور` | `commit_check.engine.BodyValidator` | دالة |
| `كوميت_تشيك_ينجين_بودي_فاليداتور_فاليدات` | `commit_check.engine.BodyValidator.validate` | دالة |
| `كوميت_تشيك_ينجين_تاج_فاليداتور` | `commit_check.engine.TagValidator` | دالة |
| `كوميت_تشيك_ينجين_تاج_فاليداتور_فاليدات` | `commit_check.engine.TagValidator.validate` | دالة |
| `كوميت_تشيك_ينجين_تشيك_اوتكوم` | `commit_check.engine.CheckOutcome` | دالة |
| `كوميت_تشيك_ينجين_تشيك_اوتكوم_إلى_قاموس` | `commit_check.engine.CheckOutcome.to_dict` | دالة |
| `كوميت_تشيك_ينجين_ديسكريبتيون_طول_فاليداتور` | `commit_check.engine.DescriptionLengthValidator` | دالة |
| `كوميت_تشيك_ينجين_ديسكريبتيون_طول_فاليداتور_فاليدات` | `commit_check.engine.DescriptionLengthValidator.validate` | دالة |
| `كوميت_تشيك_ينجين_ديكلاراتيون_بوكسيس` | `commit_check.engine.declaration_boxes` | دالة |
| `كوميت_تشيك_ينجين_سوبجيكت_طول_فاليداتور` | `commit_check.engine.SubjectLengthValidator` | دالة |
| `كوميت_تشيك_ينجين_سوبجيكت_طول_فاليداتور_فاليدات` | `commit_check.engine.SubjectLengthValidator.validate` | دالة |
| `كوميت_تشيك_ينجين_سوبجيكت_فاليداتور` | `commit_check.engine.SubjectValidator` | دالة |
| `كوميت_تشيك_ينجين_سوبجيكت_فاليداتور_فاليدات` | `commit_check.engine.SubjectValidator.validate` | دالة |
| `كوميت_تشيك_ينجين_سوبجيكت_كابيتاليزاتيون_فاليداتور` | `commit_check.engine.SubjectCapitalizationValidator` | دالة |
| `كوميت_تشيك_ينجين_سوبجيكت_يمبيراتيف_فاليداتور` | `commit_check.engine.SubjectImperativeValidator` | دالة |
| `كوميت_تشيك_ينجين_سيجنوف_فاليداتور` | `commit_check.engine.SignoffValidator` | دالة |
| `كوميت_تشيك_ينجين_سيجنوف_فاليداتور_فاليدات` | `commit_check.engine.SignoffValidator.validate` | دالة |
| `كوميت_تشيك_ينجين_عدد_وارنينجس` | `commit_check.engine.count_warnings` | دالة |
| `كوميت_تشيك_ينجين_فاليداتيون_كونتيكست` | `commit_check.engine.ValidationContext` | دالة |
| `كوميت_تشيك_ينجين_فاليداتيون_نتيجة` | `commit_check.engine.ValidationResult` | دالة |
| `كوميت_تشيك_ينجين_فاليداتيون_ينجين` | `commit_check.engine.ValidationEngine` | دالة |
| `كوميت_تشيك_ينجين_فاليداتيون_ينجين_فاليدات_كل` | `commit_check.engine.ValidationEngine.validate_all` | دالة |
| `كوميت_تشيك_ينجين_فاليداتيون_ينجين_فاليدات_كل_ديتيليد` | `commit_check.engine.ValidationEngine.validate_all_detailed` | دالة |
| `كوميت_تشيك_ينجين_فورك_بوش_فاليداتور` | `commit_check.engine.ForcePushValidator` | دالة |
| `كوميت_تشيك_ينجين_فورك_بوش_فاليداتور_فاليدات` | `commit_check.engine.ForcePushValidator.validate` | دالة |
| `كوميت_تشيك_ينجين_فيسيبل_نص` | `commit_check.engine.visible_text` | دالة |
| `كوميت_تشيك_ينجين_فيليس_فاليداتور` | `commit_check.engine.FilesValidator` | دالة |
| `كوميت_تشيك_ينجين_فيليس_فاليداتور_فاليدات` | `commit_check.engine.FilesValidator.validate` | دالة |
| `كوميت_تشيك_ينجين_كوميت_ميساج_فاليداتور` | `commit_check.engine.CommitMessageValidator` | دالة |
| `كوميت_تشيك_ينجين_كوميت_ميساج_فاليداتور_فاليدات` | `commit_check.engine.CommitMessageValidator.validate` | دالة |
| `كوميت_تشيك_ينجين_كوميت_نوع_فاليداتور` | `commit_check.engine.CommitTypeValidator` | دالة |
| `كوميت_تشيك_ينجين_كوميت_نوع_فاليداتور_فاليدات` | `commit_check.engine.CommitTypeValidator.validate` | دالة |
| `كوميت_تشيك_ينجين_لونج_بودي_أسطر` | `commit_check.engine.long_body_lines` | دالة |
| `كوميت_تشيك_ينجين_ميرج_أساس_فاليداتور` | `commit_check.engine.MergeBaseValidator` | دالة |
| `كوميت_تشيك_ينجين_ميرج_أساس_فاليداتور_فاليدات` | `commit_check.engine.MergeBaseValidator.validate` | دالة |
| `كوميت_تشيك_ينجين_هل_اوتوسكواش_سوبجيكت` | `commit_check.engine.is_autosquash_subject` | دالة |
| `كوميت_تشيك_ينجين_هل_ريفيرت_سوبجيكت` | `commit_check.engine.is_revert_subject` | دالة |
| `كوميت_تشيك_ينجين_هل_ميرج_سوبجيكت` | `commit_check.engine.is_merge_subject` | دالة |
| `كوميت_تشيك_ينجين_وفيرال_ستاتوس` | `commit_check.engine.overall_status` | دالة |
| `كوميت_تشيك_ينجين_ون_كلمات` | `commit_check.engine.own_words` | دالة |
| `كوميت_تشيك_ينجين_ي_اتريبوتيون_فاليداتور` | `commit_check.engine.AiAttributionValidator` | دالة |
| `كوميت_تشيك_ينجين_ي_اتريبوتيون_فاليداتور_فاليدات` | `commit_check.engine.AiAttributionValidator.validate` | دالة |
| `كوميت_تشيك_ينجين_ي_اوثور_فاليداتور` | `commit_check.engine.AiAuthorValidator` | دالة |
| `كوميت_تشيك_ينجين_ي_اوثور_فاليداتور_فاليدات` | `commit_check.engine.AiAuthorValidator.validate` | دالة |
| `كوميت_تشيك_ينجين_ي_تولس_ين` | `commit_check.engine.ai_tools_in` | دالة |
| `كوميت_تشيك_ينجين_ي_ديكلاراتيون_فاليداتور` | `commit_check.engine.AiDeclarationValidator` | دالة |
| `كوميت_تشيك_ينجين_ي_ديكلاراتيون_فاليداتور_فاليدات` | `commit_check.engine.AiDeclarationValidator.validate` | دالة |
| `كوميت_تشيك_ينجين_يسوي_ريفيرينك_فاليداتور` | `commit_check.engine.IssueReferenceValidator` | دالة |
| `كوميت_تشيك_ينجين_يسوي_ريفيرينك_فاليداتور_فاليدات` | `commit_check.engine.IssueReferenceValidator.validate` | دالة |
| `كوميت_تشيك_AI_ديسكلوسور_NONE` | `commit_check.AI_DISCLOSURE_NONE` | ثابت |
| `كوميت_تشيك_BOLD` | `commit_check.BOLD` | ثابت |
| `كوميت_تشيك_DIM` | `commit_check.DIM` | ثابت |
| `كوميت_تشيك_FAIL` | `commit_check.FAIL` | ثابت |
| `كوميت_تشيك_GIT_MERGE_سوبجيكت_باتيرن` | `commit_check.GIT_MERGE_SUBJECT_PATTERN` | ثابت |
| `كوميت_تشيك_GIT_ريفيرت_سوبجيكت_باتيرن` | `commit_check.GIT_REVERT_SUBJECT_PATTERN` | ثابت |
| `كوميت_تشيك_GREEN` | `commit_check.GREEN` | ثابت |
| `كوميت_تشيك_PASS` | `commit_check.PASS` | ثابت |
| `كوميت_تشيك_RED` | `commit_check.RED` | ثابت |
| `كوميت_تشيك_RESET_COLOR` | `commit_check.RESET_COLOR` | ثابت |
| `كوميت_تشيك_TYPE_تشيكينج` | `commit_check.TYPE_CHECKING` | ثابت |
| `كوميت_تشيك_إعداد_MAX_بارينت_إعداد_BYTES` | `commit_check.config.MAX_PARENT_CONFIG_BYTES` | ثابت |
| `كوميت_تشيك_إعداد_TYPE_تشيكينج` | `commit_check.config.TYPE_CHECKING` | ثابت |
| `كوميت_تشيك_إعداد_ميرجير_افتراضي_AI_اتريبوتيون` | `commit_check.config_merger.DEFAULT_AI_ATTRIBUTION` | ثابت |
| `كوميت_تشيك_إعداد_ميرجير_افتراضي_AI_ديسكلوسور_باتيرن` | `commit_check.config_merger.DEFAULT_AI_DISCLOSURE_PATTERN` | ثابت |
| `كوميت_تشيك_إعداد_ميرجير_افتراضي_TAG_REGEX` | `commit_check.config_merger.DEFAULT_TAG_REGEX` | ثابت |
| `كوميت_تشيك_اجينت_إعداد_MAX_FILE_SIZE` | `commit_check.agent_config.MAX_FILE_SIZE` | ثابت |
| `كوميت_تشيك_افتراضي_AI_اتريبوتيون` | `commit_check.DEFAULT_AI_ATTRIBUTION` | ثابت |
| `كوميت_تشيك_افتراضي_AI_ديسكلوسور_باتيرن` | `commit_check.DEFAULT_AI_DISCLOSURE_PATTERN` | ثابت |
| `كوميت_تشيك_افتراضي_ISSUE_ريفيرينك_باتيرن` | `commit_check.DEFAULT_ISSUE_REFERENCE_PATTERN` | ثابت |
| `كوميت_تشيك_افتراضي_TAG_REGEX` | `commit_check.DEFAULT_TAG_REGEX` | ثابت |
| `كوميت_تشيك_رول_بويلدير_GIT_MERGE_سوبجيكت_باتيرن` | `commit_check.rule_builder.GIT_MERGE_SUBJECT_PATTERN` | ثابت |
| `كوميت_تشيك_رول_بويلدير_GIT_ريفيرت_سوبجيكت_باتيرن` | `commit_check.rule_builder.GIT_REVERT_SUBJECT_PATTERN` | ثابت |
| `كوميت_تشيك_رول_بويلدير_افتراضي_AI_اتريبوتيون` | `commit_check.rule_builder.DEFAULT_AI_ATTRIBUTION` | ثابت |
| `كوميت_تشيك_رول_بويلدير_افتراضي_AI_ديسكلوسور_باتيرن` | `commit_check.rule_builder.DEFAULT_AI_DISCLOSURE_PATTERN` | ثابت |
| `كوميت_تشيك_رول_بويلدير_افتراضي_ISSUE_ريفيرينك_باتيرن` | `commit_check.rule_builder.DEFAULT_ISSUE_REFERENCE_PATTERN` | ثابت |
| `كوميت_تشيك_رول_بويلدير_افتراضي_TAG_REGEX` | `commit_check.rule_builder.DEFAULT_TAG_REGEX` | ثابت |
| `كوميت_تشيك_روليس_كاتالوج_RULES_DOCS_URL` | `commit_check.rules_catalog.RULES_DOCS_URL` | ثابت |
| `كوميت_تشيك_سي_بيتبوكيت_API` | `commit_check.ci.BITBUCKET_API` | ثابت |
| `كوميت_تشيك_سي_جيتلاب_ديسكريبتيون_LIMIT` | `commit_check.ci.GITLAB_DESCRIPTION_LIMIT` | ثابت |
| `كوميت_تشيك_مين_BOLD` | `commit_check.main.BOLD` | ثابت |
| `كوميت_تشيك_مين_DIM` | `commit_check.main.DIM` | ثابت |
| `كوميت_تشيك_مين_EXIT_FAIL` | `commit_check.main.EXIT_FAIL` | ثابت |
| `كوميت_تشيك_مين_EXIT_PASS` | `commit_check.main.EXIT_PASS` | ثابت |
| `كوميت_تشيك_مين_EXIT_إعداد_ERROR` | `commit_check.main.EXIT_CONFIG_ERROR` | ثابت |
| `كوميت_تشيك_مين_RESET_COLOR` | `commit_check.main.RESET_COLOR` | ثابت |
| `كوميت_تشيك_وتيل_BOLD` | `commit_check.util.BOLD` | ثابت |
| `كوميت_تشيك_وتيل_DIM` | `commit_check.util.DIM` | ثابت |
| `كوميت_تشيك_وتيل_GREEN` | `commit_check.util.GREEN` | ثابت |
| `كوميت_تشيك_وتيل_RED` | `commit_check.util.RED` | ثابت |
| `كوميت_تشيك_وتيل_RESET_COLOR` | `commit_check.util.RESET_COLOR` | ثابت |
| `كوميت_تشيك_وتيل_سيسورس_LINE` | `commit_check.util.SCISSORS_LINE` | ثابت |
| `كوميت_تشيك_وتيل_يلو` | `commit_check.util.YELLOW` | ثابت |
| `كوميت_تشيك_ي_بوليسي_ROLE_CO_اوثور` | `commit_check.ai_policy.ROLE_CO_AUTHOR` | ثابت |
| `كوميت_تشيك_ي_بوليسي_ROLE_ديسكلوسور` | `commit_check.ai_policy.ROLE_DISCLOSURE` | ثابت |
| `كوميت_تشيك_ي_بوليسي_ROLE_سيجنوف` | `commit_check.ai_policy.ROLE_SIGNOFF` | ثابت |
| `كوميت_تشيك_ي_سيجناتوريس_AI_ديسكلوسور_NONE` | `commit_check.ai_signatures.AI_DISCLOSURE_NONE` | ثابت |
| `كوميت_تشيك_ي_سيجناتوريس_ROLE_CO_اوثور` | `commit_check.ai_signatures.ROLE_CO_AUTHOR` | ثابت |
| `كوميت_تشيك_ي_سيجناتوريس_ROLE_ديسكلوسور` | `commit_check.ai_signatures.ROLE_DISCLOSURE` | ثابت |
| `كوميت_تشيك_ي_سيجناتوريس_TYPE_تشيكينج` | `commit_check.ai_signatures.TYPE_CHECKING` | ثابت |
| `كوميت_تشيك_ي_سيجناتوريس_بيانات_ROLE_CO_اوثور` | `commit_check.ai_signatures_data.ROLE_CO_AUTHOR` | ثابت |
| `كوميت_تشيك_ي_سيجناتوريس_بيانات_ROLE_STAMP` | `commit_check.ai_signatures_data.ROLE_STAMP` | ثابت |
| `كوميت_تشيك_ي_سيجناتوريس_بيانات_ROLE_ديسكلوسور` | `commit_check.ai_signatures_data.ROLE_DISCLOSURE` | ثابت |
| `كوميت_تشيك_ي_سيجناتوريس_بيانات_ROLE_سيجنوف` | `commit_check.ai_signatures_data.ROLE_SIGNOFF` | ثابت |
| `كوميت_تشيك_يلو` | `commit_check.YELLOW` | ثابت |
| `كوميت_تشيك_ينجين_GIT_MERGE_سوبجيكت_باتيرن` | `commit_check.engine.GIT_MERGE_SUBJECT_PATTERN` | ثابت |
| `كوميت_تشيك_ينجين_GIT_ريفيرت_سوبجيكت_باتيرن` | `commit_check.engine.GIT_REVERT_SUBJECT_PATTERN` | ثابت |
| `كوميت_تشيك_ينجين_MAX_AGENT_FILE_SIZE` | `commit_check.engine.MAX_AGENT_FILE_SIZE` | ثابت |
| `كوميت_تشيك_ينجين_فاليداتيون_نتيجة_FAIL` | `commit_check.engine.ValidationResult.FAIL` | ثابت |
| `كوميت_تشيك_ينجين_فاليداتيون_نتيجة_PASS` | `commit_check.engine.ValidationResult.PASS` | ثابت |
| `كوميت_تشيك_ينجين_فاليداتيون_نتيجة_SKIP` | `commit_check.engine.ValidationResult.SKIP` | ثابت |
| `كوميت_تشيك_ينجين_فورك_بوش_فاليداتور_ZERO_SHA` | `commit_check.engine.ForcePushValidator.ZERO_SHA` | ثابت |
