# مكتبة heyducky للغة APL

مكتبة heyducky للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `heyducky`.

## التثبيت

```
عمار مكتبة تحميل heyducky
```

أو من داخل مشروعك:

```apl
استورد heyducky
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `heyducky`، فلازم تكون متسطبة:

```
pip install heyducky
```

## الكلمات اللي بتضيفها

**229 عنصراً عربياً** (الدوال: 186، الثوابت: 43).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `هيدوكي_إعداد_إعداد` | `heyducky.config.Config` | دالة |
| `هيدوكي_إعداد_إعداد_إلى_قاموس` | `heyducky.config.Config.to_dict` | دالة |
| `هيدوكي_إعداد_إعداد_حمّل` | `heyducky.config.Config.load` | دالة |
| `هيدوكي_إعداد_إعداد_ساف` | `heyducky.config.Config.save` | دالة |
| `هيدوكي_إعداد_إعداد_فروم_قاموس` | `heyducky.config.Config.from_dict` | دالة |
| `هيدوكي_اب_هي_دوكي_اب` | `heyducky.app.HeyDuckyApp` | دالة |
| `هيدوكي_اب_هي_دوكي_اب_اكتيون_افتح_بروجيكت` | `heyducky.app.HeyDuckyApp.action_open_project` | دالة |
| `هيدوكي_اب_هي_دوكي_اب_اكتيون_توجل_تري_فوكوس` | `heyducky.app.HeyDuckyApp.action_toggle_tree_focus` | دالة |
| `هيدوكي_اب_هي_دوكي_اب_اكتيون_توجل_تس` | `heyducky.app.HeyDuckyApp.action_toggle_tts` | دالة |
| `هيدوكي_اب_هي_دوكي_اب_اكتيون_توجل_ريكوردينج` | `heyducky.app.HeyDuckyApp.action_toggle_recording` | دالة |
| `هيدوكي_اب_هي_دوكي_اب_اكتيون_ديبوج_ستيب_وفير` | `heyducky.app.HeyDuckyApp.action_debug_step_over` | دالة |
| `هيدوكي_اب_هي_دوكي_اب_اكتيون_ديبوج_ستيب_ينتو` | `heyducky.app.HeyDuckyApp.action_debug_step_into` | دالة |
| `هيدوكي_اب_هي_دوكي_اب_اكتيون_ديبوج_كونتينوي` | `heyducky.app.HeyDuckyApp.action_debug_continue` | دالة |
| `هيدوكي_اب_هي_دوكي_اب_اكتيون_ريموت_كونيكت` | `heyducky.app.HeyDuckyApp.action_remote_connect` | دالة |
| `هيدوكي_اب_هي_دوكي_اب_اكتيون_شو_تاب` | `heyducky.app.HeyDuckyApp.action_show_tab` | دالة |
| `هيدوكي_اب_هي_دوكي_اب_اكتيون_شو_سيتينجس` | `heyducky.app.HeyDuckyApp.action_show_settings` | دالة |
| `هيدوكي_اب_هي_دوكي_اب_اكتيون_شو_هيستوري` | `heyducky.app.HeyDuckyApp.action_show_history` | دالة |
| `هيدوكي_اب_هي_دوكي_اب_اكتيون_كويت` | `heyducky.app.HeyDuckyApp.action_quit` | دالة |
| `هيدوكي_اب_هي_دوكي_اب_اكتيون_يكسبورت_سيسيون` | `heyducky.app.HeyDuckyApp.action_export_session` | دالة |
| `هيدوكي_اب_هي_دوكي_اب_عند_ديريكتوري_تري_ملف_سيليكتيد` | `heyducky.app.HeyDuckyApp.on_directory_tree_file_selected` | دالة |
| `هيدوكي_اب_هي_دوكي_اب_عند_ماونت` | `heyducky.app.HeyDuckyApp.on_mount` | دالة |
| `هيدوكي_اب_هي_دوكي_اب_كومبوس` | `heyducky.app.HeyDuckyApp.compose` | دالة |
| `هيدوكي_بروجيكت_ديتيكت_بروجيكت_روت` | `heyducky.project.detect_project_root` | دالة |
| `هيدوكي_تس_TTS_هاندلير` | `heyducky.tts.TTSHandler` | دالة |
| `هيدوكي_تس_TTS_هاندلير_إيقاف` | `heyducky.tts.TTSHandler.stop` | دالة |
| `هيدوكي_تس_TTS_هاندلير_توجل` | `heyducky.tts.TTSHandler.toggle` | دالة |
| `هيدوكي_تس_TTS_هاندلير_سبيك` | `heyducky.tts.TTSHandler.speak` | دالة |
| `هيدوكي_تس_TTS_هاندلير_شوتدون` | `heyducky.tts.TTSHandler.shutdown` | دالة |
| `هيدوكي_تس_قسّم_سينتينسيس` | `heyducky.tts.split_sentences` | دالة |
| `هيدوكي_تشات_هيستوري_تشات_هيستوري` | `heyducky.chat_history.ChatHistory` | دالة |
| `هيدوكي_تشات_هيستوري_تشات_هيستوري_أضف` | `heyducky.chat_history.ChatHistory.add` | دالة |
| `هيدوكي_تشات_هيستوري_تشات_هيستوري_جديد_سيسيون` | `heyducky.chat_history.ChatHistory.new_session` | دالة |
| `هيدوكي_تشات_هيستوري_تشات_هيستوري_حمّل_سيسيون` | `heyducky.chat_history.ChatHistory.load_session` | دالة |
| `هيدوكي_تشات_هيستوري_تشات_هيستوري_سيرتش_سيسيونس` | `heyducky.chat_history.ChatHistory.search_sessions` | دالة |
| `هيدوكي_تشات_هيستوري_تشات_هيستوري_سيسيونس_مجمّع_حسب_تاريخ` | `heyducky.chat_history.ChatHistory.sessions_grouped_by_date` | دالة |
| `هيدوكي_تشات_هيستوري_تشات_هيستوري_قائمة_سيسيونس` | `heyducky.chat_history.ChatHistory.list_sessions` | دالة |
| `هيدوكي_تشات_هيستوري_تشات_هيستوري_يكسبورت_كورينت_ماركدون` | `heyducky.chat_history.ChatHistory.export_current_markdown` | دالة |
| `هيدوكي_جيت_يكسيكوتور_جيت_كوماند_بلوكيد` | `heyducky.git_executor.GitCommandBlocked` | دالة |
| `هيدوكي_جيت_يكسيكوتور_جيت_يكسيكوتور` | `heyducky.git_executor.GitExecutor` | دالة |
| `هيدوكي_جيت_يكسيكوتور_جيت_يكسيكوتور_شغّل` | `heyducky.git_executor.GitExecutor.run` | دالة |
| `هيدوكي_جيت_يكسيكوتور_جيت_يكسيكوتور_هل_الويد` | `heyducky.git_executor.GitExecutor.is_allowed` | دالة |
| `هيدوكي_ديبوجير_أنواع_DAP_ريسبونس` | `heyducky.debugger.types.DAPResponse` | دالة |
| `هيدوكي_ديبوجير_أنواع_DAP_ريسبونس_فروم_قاموس` | `heyducky.debugger.types.DAPResponse.from_dict` | دالة |
| `هيدوكي_ديبوجير_أنواع_DAP_ريكويست` | `heyducky.debugger.types.DAPRequest` | دالة |
| `هيدوكي_ديبوجير_أنواع_DAP_ريكويست_إلى_قاموس` | `heyducky.debugger.types.DAPRequest.to_dict` | دالة |
| `هيدوكي_ديبوجير_أنواع_DAP_يفينت` | `heyducky.debugger.types.DAPEvent` | دالة |
| `هيدوكي_ديبوجير_أنواع_DAP_يفينت_فروم_قاموس` | `heyducky.debugger.types.DAPEvent.from_dict` | دالة |
| `هيدوكي_ديبوجير_أنواع_ديكود_ميساجيس` | `heyducky.debugger.types.decode_messages` | دالة |
| `هيدوكي_ديبوجير_أنواع_ينكود_ميساج` | `heyducky.debugger.types.encode_message` | دالة |
| `هيدوكي_ديبوجير_ادابتيرس_ادابتير_إعداد` | `heyducky.debugger.adapters.AdapterConfig` | دالة |
| `هيدوكي_ديبوجير_ادابتيرس_جلب_ادابتير_إعداد` | `heyducky.debugger.adapters.get_adapter_config` | دالة |
| `هيدوكي_ديبوجير_ادابتيرس_ديتيكت_لانجواج` | `heyducky.debugger.adapters.detect_language` | دالة |
| `هيدوكي_ديبوجير_ترانسبورت_TCP_ترانسبورت` | `heyducky.debugger.transport.TCPTransport` | دالة |
| `هيدوكي_ديبوجير_ترانسبورت_TCP_ترانسبورت_أغلق` | `heyducky.debugger.transport.TCPTransport.close` | دالة |
| `هيدوكي_ديبوجير_ترانسبورت_TCP_ترانسبورت_بدء` | `heyducky.debugger.transport.TCPTransport.start` | دالة |
| `هيدوكي_ديبوجير_ترانسبورت_TCP_ترانسبورت_سيند` | `heyducky.debugger.transport.TCPTransport.send` | دالة |
| `هيدوكي_ديبوجير_ترانسبورت_أساس_ترانسبورت` | `heyducky.debugger.transport.BaseTransport` | دالة |
| `هيدوكي_ديبوجير_ترانسبورت_أساس_ترانسبورت_أغلق` | `heyducky.debugger.transport.BaseTransport.close` | دالة |
| `هيدوكي_ديبوجير_ترانسبورت_أساس_ترانسبورت_بدء` | `heyducky.debugger.transport.BaseTransport.start` | دالة |
| `هيدوكي_ديبوجير_ترانسبورت_أساس_ترانسبورت_سيند` | `heyducky.debugger.transport.BaseTransport.send` | دالة |
| `هيدوكي_ديبوجير_ترانسبورت_ستديو_ترانسبورت` | `heyducky.debugger.transport.StdioTransport` | دالة |
| `هيدوكي_ديبوجير_ترانسبورت_ستديو_ترانسبورت_أغلق` | `heyducky.debugger.transport.StdioTransport.close` | دالة |
| `هيدوكي_ديبوجير_ترانسبورت_ستديو_ترانسبورت_بدء` | `heyducky.debugger.transport.StdioTransport.start` | دالة |
| `هيدوكي_ديبوجير_ترانسبورت_ستديو_ترانسبورت_سيند` | `heyducky.debugger.transport.StdioTransport.send` | دالة |
| `هيدوكي_ديبوجير_تول_يكسيكوتور_تول_يكسيكوتور` | `heyducky.debugger.tool_executor.ToolExecutor` | دالة |
| `هيدوكي_ديبوجير_تول_يكسيكوتور_تول_يكسيكوتور_يكسيكوت` | `heyducky.debugger.tool_executor.ToolExecutor.execute` | دالة |
| `هيدوكي_ديبوجير_داب_كلينت_DAP_كلينت` | `heyducky.debugger.dap_client.DAPClient` | دالة |
| `هيدوكي_ديبوجير_داب_كلينت_DAP_كلينت_اتاتش` | `heyducky.debugger.dap_client.DAPClient.attach` | دالة |
| `هيدوكي_ديبوجير_داب_كلينت_DAP_كلينت_بدء_تكب` | `heyducky.debugger.dap_client.DAPClient.start_tcp` | دالة |
| `هيدوكي_ديبوجير_داب_كلينت_DAP_كلينت_بدء_ستديو` | `heyducky.debugger.dap_client.DAPClient.start_stdio` | دالة |
| `هيدوكي_ديبوجير_داب_كلينت_DAP_كلينت_جلب_ساورك` | `heyducky.debugger.dap_client.DAPClient.get_source` | دالة |
| `هيدوكي_ديبوجير_داب_كلينت_DAP_كلينت_جلب_ستاك_تراك` | `heyducky.debugger.dap_client.DAPClient.get_stack_trace` | دالة |
| `هيدوكي_ديبوجير_داب_كلينت_DAP_كلينت_جلب_سكوبيس` | `heyducky.debugger.dap_client.DAPClient.get_scopes` | دالة |
| `هيدوكي_ديبوجير_داب_كلينت_DAP_كلينت_جلب_فاريابليس` | `heyducky.debugger.dap_client.DAPClient.get_variables` | دالة |
| `هيدوكي_ديبوجير_داب_كلينت_DAP_كلينت_ديسكونيكت` | `heyducky.debugger.dap_client.DAPClient.disconnect` | دالة |
| `هيدوكي_ديبوجير_داب_كلينت_DAP_كلينت_ستيب_اوت` | `heyducky.debugger.dap_client.DAPClient.step_out` | دالة |
| `هيدوكي_ديبوجير_داب_كلينت_DAP_كلينت_ستيب_وفير` | `heyducky.debugger.dap_client.DAPClient.step_over` | دالة |
| `هيدوكي_ديبوجير_داب_كلينت_DAP_كلينت_ستيب_ينتو` | `heyducky.debugger.dap_client.DAPClient.step_into` | دالة |
| `هيدوكي_ديبوجير_داب_كلينت_DAP_كلينت_سيند_ريكويست` | `heyducky.debugger.dap_client.DAPClient.send_request` | دالة |
| `هيدوكي_ديبوجير_داب_كلينت_DAP_كلينت_ضبط_بريكبوينت` | `heyducky.debugger.dap_client.DAPClient.set_breakpoint` | دالة |
| `هيدوكي_ديبوجير_داب_كلينت_DAP_كلينت_عند_يفينت` | `heyducky.debugger.dap_client.DAPClient.on_event` | دالة |
| `هيدوكي_ديبوجير_داب_كلينت_DAP_كلينت_كونتينوي_يكسيكوتيون` | `heyducky.debugger.dap_client.DAPClient.continue_execution` | دالة |
| `هيدوكي_ديبوجير_داب_كلينت_DAP_كلينت_كونفيجوراتيون_دون` | `heyducky.debugger.dap_client.DAPClient.configuration_done` | دالة |
| `هيدوكي_ديبوجير_داب_كلينت_DAP_كلينت_لاونتش` | `heyducky.debugger.dap_client.DAPClient.launch` | دالة |
| `هيدوكي_ديبوجير_داب_كلينت_DAP_كلينت_يفالوات` | `heyducky.debugger.dap_client.DAPClient.evaluate` | دالة |
| `هيدوكي_ديبوجير_داب_كلينت_DAP_كلينت_ينيتياليز` | `heyducky.debugger.dap_client.DAPClient.initialize` | دالة |
| `هيدوكي_ديبوجير_سيسيون_ديبوج_سيسيون` | `heyducky.debugger.session.DebugSession` | دالة |
| `هيدوكي_ديبوجير_سيسيون_ديبوج_سيسيون_إيقاف` | `heyducky.debugger.session.DebugSession.stop` | دالة |
| `هيدوكي_ديبوجير_سيسيون_ديبوج_سيسيون_بدء` | `heyducky.debugger.session.DebugSession.start` | دالة |
| `هيدوكي_ديبوجير_سيسيون_ديبوج_سيسيون_بدء_اتاتش` | `heyducky.debugger.session.DebugSession.start_attach` | دالة |
| `هيدوكي_ريموت_اجينت_جلب_ادابتير_كوماند` | `heyducky.remote.agent.get_adapter_command` | دالة |
| `هيدوكي_ريموت_اجينت_ديتيكت_لانجواج` | `heyducky.remote.agent.detect_language` | دالة |
| `هيدوكي_ريموت_اجينت_ريموت_اجينت` | `heyducky.remote.agent.RemoteAgent` | دالة |
| `هيدوكي_ريموت_اجينت_ريموت_اجينت_إيقاف` | `heyducky.remote.agent.RemoteAgent.stop` | دالة |
| `هيدوكي_ريموت_اجينت_ريموت_اجينت_انتظار` | `heyducky.remote.agent.RemoteAgent.wait` | دالة |
| `هيدوكي_ريموت_اجينت_ريموت_اجينت_بدء` | `heyducky.remote.agent.RemoteAgent.start` | دالة |
| `هيدوكي_ريموت_ريلي_DAP_ريلي` | `heyducky.remote.relay.DAPRelay` | دالة |
| `هيدوكي_ريموت_ريلي_DAP_ريلي_إيقاف` | `heyducky.remote.relay.DAPRelay.stop` | دالة |
| `هيدوكي_ريموت_ريلي_DAP_ريلي_انتظار_فور_ادابتير` | `heyducky.remote.relay.DAPRelay.wait_for_adapter` | دالة |
| `هيدوكي_ريموت_ريلي_DAP_ريلي_بدء` | `heyducky.remote.relay.DAPRelay.start` | دالة |
| `هيدوكي_ريموت_ملف_سيرفير_ملف_سيرفير` | `heyducky.remote.file_server.FileServer` | دالة |
| `هيدوكي_ريموت_ملف_سيرفير_ملف_سيرفير_إيقاف` | `heyducky.remote.file_server.FileServer.stop` | دالة |
| `هيدوكي_ريموت_ملف_سيرفير_ملف_سيرفير_بدء` | `heyducky.remote.file_server.FileServer.start` | دالة |
| `هيدوكي_ريموت_ملف_كلينت_ريموت_ملف_كلينت` | `heyducky.remote.file_client.RemoteFileClient` | دالة |
| `هيدوكي_ريموت_ملف_كلينت_ريموت_ملف_كلينت_أغلق` | `heyducky.remote.file_client.RemoteFileClient.close` | دالة |
| `هيدوكي_ريموت_ملف_كلينت_ريموت_ملف_كلينت_اقرأ_ملف` | `heyducky.remote.file_client.RemoteFileClient.read_file` | دالة |
| `هيدوكي_ريموت_ملف_كلينت_ريموت_ملف_كلينت_بينج` | `heyducky.remote.file_client.RemoteFileClient.ping` | دالة |
| `هيدوكي_ريموت_ملف_كلينت_ريموت_ملف_كلينت_قائمة_دير` | `heyducky.remote.file_client.RemoteFileClient.list_dir` | دالة |
| `هيدوكي_ريموت_ملف_كلينت_ريموت_ملف_كلينت_كونيكت` | `heyducky.remote.file_client.RemoteFileClient.connect` | دالة |
| `هيدوكي_ويدجيتس_استدعاء_ستاك_استدعاء_ستاك_عرض` | `heyducky.widgets.call_stack.CallStackView` | دالة |
| `هيدوكي_ويدجيتس_استدعاء_ستاك_استدعاء_ستاك_عرض_حدّث_فراميس` | `heyducky.widgets.call_stack.CallStackView.update_frames` | دالة |
| `هيدوكي_ويدجيتس_استدعاء_ستاك_استدعاء_ستاك_عرض_عند_ماونت` | `heyducky.widgets.call_stack.CallStackView.on_mount` | دالة |
| `هيدوكي_ويدجيتس_بروجيكت_تري_بروجيكت_تري` | `heyducky.widgets.project_tree.ProjectTree` | دالة |
| `هيدوكي_ويدجيتس_بروجيكت_تري_بروجيكت_تري_ريفيل_مسار` | `heyducky.widgets.project_tree.ProjectTree.reveal_path` | دالة |
| `هيدوكي_ويدجيتس_بروجيكت_تري_بروجيكت_تري_صفّي_باثس` | `heyducky.widgets.project_tree.ProjectTree.filter_paths` | دالة |
| `هيدوكي_ويدجيتس_ديبوج_اوتبوت_ديبوج_اوتبوت_عرض` | `heyducky.widgets.debug_output.DebugOutputView` | دالة |
| `هيدوكي_ويدجيتس_ديبوج_اوتبوت_ديبوج_اوتبوت_عرض_أضف_ستداوت` | `heyducky.widgets.debug_output.DebugOutputView.add_stdout` | دالة |
| `هيدوكي_ويدجيتس_ديبوج_اوتبوت_ديبوج_اوتبوت_عرض_أضف_ستدير` | `heyducky.widgets.debug_output.DebugOutputView.add_stderr` | دالة |
| `هيدوكي_ويدجيتس_ديبوج_اوتبوت_ديبوج_اوتبوت_عرض_عند_ماونت` | `heyducky.widgets.debug_output.DebugOutputView.on_mount` | دالة |
| `هيدوكي_ويدجيتس_ريموت_كونيكت_ريموت_تارجيت` | `heyducky.widgets.remote_connect.RemoteTarget` | دالة |
| `هيدوكي_ويدجيتس_ريموت_كونيكت_ريموت_كونيكت_سكرين` | `heyducky.widgets.remote_connect.RemoteConnectScreen` | دالة |
| `هيدوكي_ويدجيتس_ريموت_كونيكت_ريموت_كونيكت_سكرين_اكتيون_كانسيل` | `heyducky.widgets.remote_connect.RemoteConnectScreen.action_cancel` | دالة |
| `هيدوكي_ويدجيتس_ريموت_كونيكت_ريموت_كونيكت_سكرين_عند_بوتون_بريسيد` | `heyducky.widgets.remote_connect.RemoteConnectScreen.on_button_pressed` | دالة |
| `هيدوكي_ويدجيتس_ريموت_كونيكت_ريموت_كونيكت_سكرين_عند_ماونت` | `heyducky.widgets.remote_connect.RemoteConnectScreen.on_mount` | دالة |
| `هيدوكي_ويدجيتس_ريموت_كونيكت_ريموت_كونيكت_سكرين_كومبوس` | `heyducky.widgets.remote_connect.RemoteConnectScreen.compose` | دالة |
| `هيدوكي_ويدجيتس_ساورك_عرض_ساورك_عرض` | `heyducky.widgets.source_view.SourceView` | دالة |
| `هيدوكي_ويدجيتس_ساورك_عرض_ساورك_عرض_توجل_بريكبوينت` | `heyducky.widgets.source_view.SourceView.toggle_breakpoint` | دالة |
| `هيدوكي_ويدجيتس_ساورك_عرض_ساورك_عرض_حمّل_ساورك` | `heyducky.widgets.source_view.SourceView.load_source` | دالة |
| `هيدوكي_ويدجيتس_ساورك_عرض_ساورك_عرض_ضبط_كورينت_سطر` | `heyducky.widgets.source_view.SourceView.set_current_line` | دالة |
| `هيدوكي_ويدجيتس_ساورك_عرض_ساورك_عرض_عند_ماونت` | `heyducky.widgets.source_view.SourceView.on_mount` | دالة |
| `هيدوكي_ويدجيتس_ستاتوس_بار_فويك_ستاتوس_بار` | `heyducky.widgets.status_bar.VoiceStatusBar` | دالة |
| `هيدوكي_ويدجيتس_ستاتوس_بار_فويك_ستاتوس_بار_ريندير` | `heyducky.widgets.status_bar.VoiceStatusBar.render` | دالة |
| `هيدوكي_ويدجيتس_سيتينجس_سكرين_سيتينجس_سكرين` | `heyducky.widgets.settings_screen.SettingsScreen` | دالة |
| `هيدوكي_ويدجيتس_سيتينجس_سكرين_سيتينجس_سكرين_اكتيون_كانسيل` | `heyducky.widgets.settings_screen.SettingsScreen.action_cancel` | دالة |
| `هيدوكي_ويدجيتس_سيتينجس_سكرين_سيتينجس_سكرين_عند_بوتون_بريسيد` | `heyducky.widgets.settings_screen.SettingsScreen.on_button_pressed` | دالة |
| `هيدوكي_ويدجيتس_سيتينجس_سكرين_سيتينجس_سكرين_كومبوس` | `heyducky.widgets.settings_screen.SettingsScreen.compose` | دالة |
| `هيدوكي_ويدجيتس_فاريابليس_فاريابليس_عرض` | `heyducky.widgets.variables.VariablesView` | دالة |
| `هيدوكي_ويدجيتس_فاريابليس_فاريابليس_عرض_أضف_واتش` | `heyducky.widgets.variables.VariablesView.add_watch` | دالة |
| `هيدوكي_ويدجيتس_فاريابليس_فاريابليس_عرض_احذف_واتش` | `heyducky.widgets.variables.VariablesView.remove_watch` | دالة |
| `هيدوكي_ويدجيتس_فاريابليس_فاريابليس_عرض_حدّث_فاريابليس` | `heyducky.widgets.variables.VariablesView.update_variables` | دالة |
| `هيدوكي_ويدجيتس_فاريابليس_فاريابليس_عرض_عند_ماونت` | `heyducky.widgets.variables.VariablesView.on_mount` | دالة |
| `هيدوكي_ويدجيتس_فولدير_بيكير_فولدير_بيكير_سكرين` | `heyducky.widgets.folder_picker.FolderPickerScreen` | دالة |
| `هيدوكي_ويدجيتس_فولدير_بيكير_فولدير_بيكير_سكرين_اكتيون_حمّل_فولدير` | `heyducky.widgets.folder_picker.FolderPickerScreen.action_load_folder` | دالة |
| `هيدوكي_ويدجيتس_فولدير_بيكير_فولدير_بيكير_سكرين_اكتيون_كانسيل` | `heyducky.widgets.folder_picker.FolderPickerScreen.action_cancel` | دالة |
| `هيدوكي_ويدجيتس_فولدير_بيكير_فولدير_بيكير_سكرين_عند_بوتون_بريسيد` | `heyducky.widgets.folder_picker.FolderPickerScreen.on_button_pressed` | دالة |
| `هيدوكي_ويدجيتس_فولدير_بيكير_فولدير_بيكير_سكرين_عند_ديريكتوري_تري_كورسور_تشانجيد` | `heyducky.widgets.folder_picker.FolderPickerScreen.on_directory_tree_cursor_changed` | دالة |
| `هيدوكي_ويدجيتس_فولدير_بيكير_فولدير_بيكير_سكرين_عند_ماونت` | `heyducky.widgets.folder_picker.FolderPickerScreen.on_mount` | دالة |
| `هيدوكي_ويدجيتس_فولدير_بيكير_فولدير_بيكير_سكرين_كومبوس` | `heyducky.widgets.folder_picker.FolderPickerScreen.compose` | دالة |
| `هيدوكي_ويدجيتس_كونفيرساتيون_كونفيرساتيون_عرض` | `heyducky.widgets.conversation.ConversationView` | دالة |
| `هيدوكي_ويدجيتس_كونفيرساتيون_كونفيرساتيون_عرض_أضف_تول_ميساج` | `heyducky.widgets.conversation.ConversationView.add_tool_message` | دالة |
| `هيدوكي_ويدجيتس_كونفيرساتيون_كونفيرساتيون_عرض_أضف_سيستيم_ميساج` | `heyducky.widgets.conversation.ConversationView.add_system_message` | دالة |
| `هيدوكي_ويدجيتس_كونفيرساتيون_كونفيرساتيون_عرض_أضف_وسير_ميساج` | `heyducky.widgets.conversation.ConversationView.add_user_message` | دالة |
| `هيدوكي_ويدجيتس_كونفيرساتيون_كونفيرساتيون_عرض_أضف_ي_ميساج` | `heyducky.widgets.conversation.ConversationView.add_ai_message` | دالة |
| `هيدوكي_ويدجيتس_كونفيرساتيون_كونفيرساتيون_عرض_ألحق_ي_مقطع` | `heyducky.widgets.conversation.ConversationView.append_ai_chunk` | دالة |
| `هيدوكي_ويدجيتس_كونفيرساتيون_كونفيرساتيون_عرض_بدء_ي_تدفق` | `heyducky.widgets.conversation.ConversationView.start_ai_stream` | دالة |
| `هيدوكي_ويدجيتس_كونفيرساتيون_كونفيرساتيون_عرض_عند_ماونت` | `heyducky.widgets.conversation.ConversationView.on_mount` | دالة |
| `هيدوكي_ويدجيتس_كونفيرساتيون_كونفيرساتيون_عرض_فينيش_ي_تدفق` | `heyducky.widgets.conversation.ConversationView.finish_ai_stream` | دالة |
| `هيدوكي_ويدجيتس_هيستوري_سكرين_هيستوري_سكرين` | `heyducky.widgets.history_screen.HistoryScreen` | دالة |
| `هيدوكي_ويدجيتس_هيستوري_سكرين_هيستوري_سكرين_اكتيون_سيليكت_سيسيون` | `heyducky.widgets.history_screen.HistoryScreen.action_select_session` | دالة |
| `هيدوكي_ويدجيتس_هيستوري_سكرين_هيستوري_سكرين_اكتيون_كانسيل` | `heyducky.widgets.history_screen.HistoryScreen.action_cancel` | دالة |
| `هيدوكي_ويدجيتس_هيستوري_سكرين_هيستوري_سكرين_عند_خيار_قائمة_خيار_سيليكتيد` | `heyducky.widgets.history_screen.HistoryScreen.on_option_list_option_selected` | دالة |
| `هيدوكي_ويدجيتس_هيستوري_سكرين_هيستوري_سكرين_عند_ماونت` | `heyducky.widgets.history_screen.HistoryScreen.on_mount` | دالة |
| `هيدوكي_ويدجيتس_هيستوري_سكرين_هيستوري_سكرين_عند_ينبوت_تشانجيد` | `heyducky.widgets.history_screen.HistoryScreen.on_input_changed` | دالة |
| `هيدوكي_ويدجيتس_هيستوري_سكرين_هيستوري_سكرين_كومبوس` | `heyducky.widgets.history_screen.HistoryScreen.compose` | دالة |
| `هيدوكي_ي_بروفيدير_AI_بروفيدير` | `heyducky.ai.provider.AIProvider` | دالة |
| `هيدوكي_ي_بروفيدير_AI_بروفيدير_تدفق_ميساج` | `heyducky.ai.provider.AIProvider.stream_message` | دالة |
| `هيدوكي_ي_بروفيدير_AI_بروفيدير_سيند_ميساج` | `heyducky.ai.provider.AIProvider.send_message` | دالة |
| `هيدوكي_ي_بروفيدير_AI_بروفيدير_عدد_توكينس` | `heyducky.ai.provider.AIProvider.count_tokens` | دالة |
| `هيدوكي_ي_بروفيدير_AI_بروفيدير_موديل_اسم` | `heyducky.ai.provider.AIProvider.model_name` | دالة |
| `هيدوكي_ي_بروفيدير_AI_ريسبونس` | `heyducky.ai.provider.AIResponse` | دالة |
| `هيدوكي_ي_بروفيدير_AI_ريسبونس_كوست` | `heyducky.ai.provider.AIResponse.cost` | دالة |
| `هيدوكي_ي_بروفيدير_تدفق_يفينت` | `heyducky.ai.provider.StreamEvent` | دالة |
| `هيدوكي_ي_بروفيدير_تول_استدعاء` | `heyducky.ai.provider.ToolCall` | دالة |
| `هيدوكي_ي_برومبتس_هومانيز_ريسبونس` | `heyducky.ai.prompts.humanize_response` | دالة |
| `هيدوكي_ي_كلاود_كلاود_بروفيدير` | `heyducky.ai.claude.ClaudeProvider` | دالة |
| `هيدوكي_ي_كلاود_كلاود_بروفيدير_تدفق_ميساج` | `heyducky.ai.claude.ClaudeProvider.stream_message` | دالة |
| `هيدوكي_ي_كلاود_كلاود_بروفيدير_سيند_ميساج` | `heyducky.ai.claude.ClaudeProvider.send_message` | دالة |
| `هيدوكي_ي_كلاود_كلاود_بروفيدير_عدد_توكينس` | `heyducky.ai.claude.ClaudeProvider.count_tokens` | دالة |
| `هيدوكي_ي_كلاود_كلاود_بروفيدير_موديل_اسم` | `heyducky.ai.claude.ClaudeProvider.model_name` | دالة |
| `هيدوكي_ي_ورتشيستراتور_ورتشيستراتور` | `heyducky.ai.orchestrator.Orchestrator` | دالة |
| `هيدوكي_ي_ورتشيستراتور_ورتشيستراتور_أضف_تول_نتيجة` | `heyducky.ai.orchestrator.Orchestrator.add_tool_result` | دالة |
| `هيدوكي_ي_ورتشيستراتور_ورتشيستراتور_تشات` | `heyducky.ai.orchestrator.Orchestrator.chat` | دالة |
| `هيدوكي_ي_ورتشيستراتور_ورتشيستراتور_تشات_ستريمينج` | `heyducky.ai.orchestrator.Orchestrator.chat_streaming` | دالة |
| `هيدوكي_ي_ورتشيستراتور_ورتشيستراتور_جلب_حالة` | `heyducky.ai.orchestrator.Orchestrator.get_state` | دالة |
| `هيدوكي_ي_ورتشيستراتور_ورتشيستراتور_ريستور_حالة` | `heyducky.ai.orchestrator.Orchestrator.restore_state` | دالة |
| `هيدوكي_ي_ورتشيستراتور_ورتشيستراتور_ريسيت` | `heyducky.ai.orchestrator.Orchestrator.reset` | دالة |
| `هيدوكي_اب_هي_دوكي_اب_CSS` | `heyducky.app.HeyDuckyApp.CSS` | ثابت |
| `هيدوكي_اب_هي_دوكي_اب_SUB_TITLE` | `heyducky.app.HeyDuckyApp.SUB_TITLE` | ثابت |
| `هيدوكي_اب_هي_دوكي_اب_TITLE` | `heyducky.app.HeyDuckyApp.TITLE` | ثابت |
| `هيدوكي_ديبوجير_تول_يكسيكوتور_TYPE_تشيكينج` | `heyducky.debugger.tool_executor.TYPE_CHECKING` | ثابت |
| `هيدوكي_ريموت_جوي_ستيليس_BASE` | `heyducky.remote.gui.styles.BASE` | ثابت |
| `هيدوكي_ريموت_جوي_ستيليس_BLUE` | `heyducky.remote.gui.styles.BLUE` | ثابت |
| `هيدوكي_ريموت_جوي_ستيليس_CRUST` | `heyducky.remote.gui.styles.CRUST` | ثابت |
| `هيدوكي_ريموت_جوي_ستيليس_FONT_MONO` | `heyducky.remote.gui.styles.FONT_MONO` | ثابت |
| `هيدوكي_ريموت_جوي_ستيليس_FONT_UI` | `heyducky.remote.gui.styles.FONT_UI` | ثابت |
| `هيدوكي_ريموت_جوي_ستيليس_GREEN` | `heyducky.remote.gui.styles.GREEN` | ثابت |
| `هيدوكي_ريموت_جوي_ستيليس_PEACH` | `heyducky.remote.gui.styles.PEACH` | ثابت |
| `هيدوكي_ريموت_جوي_ستيليس_RED` | `heyducky.remote.gui.styles.RED` | ثابت |
| `هيدوكي_ريموت_جوي_ستيليس_TEAL` | `heyducky.remote.gui.styles.TEAL` | ثابت |
| `هيدوكي_ريموت_جوي_ستيليس_TEXT` | `heyducky.remote.gui.styles.TEXT` | ثابت |
| `هيدوكي_ريموت_جوي_ستيليس_ستيليشيت` | `heyducky.remote.gui.styles.STYLESHEET` | ثابت |
| `هيدوكي_ريموت_جوي_ستيليس_سوبتيكست0` | `heyducky.remote.gui.styles.SUBTEXT0` | ثابت |
| `هيدوكي_ريموت_جوي_ستيليس_سورفاسي0` | `heyducky.remote.gui.styles.SURFACE0` | ثابت |
| `هيدوكي_ريموت_جوي_ستيليس_سورفاسي1` | `heyducky.remote.gui.styles.SURFACE1` | ثابت |
| `هيدوكي_ريموت_جوي_ستيليس_سورفاسي2` | `heyducky.remote.gui.styles.SURFACE2` | ثابت |
| `هيدوكي_ريموت_جوي_ستيليس_لافيندير` | `heyducky.remote.gui.styles.LAVENDER` | ثابت |
| `هيدوكي_ريموت_جوي_ستيليس_مانتل` | `heyducky.remote.gui.styles.MANTLE` | ثابت |
| `هيدوكي_ريموت_جوي_ستيليس_وفيرلي0` | `heyducky.remote.gui.styles.OVERLAY0` | ثابت |
| `هيدوكي_ريموت_جوي_ستيليس_وفيرلي1` | `heyducky.remote.gui.styles.OVERLAY1` | ثابت |
| `هيدوكي_ريموت_جوي_ستيليس_يلو` | `heyducky.remote.gui.styles.YELLOW` | ثابت |
| `هيدوكي_ويدجيتس_استدعاء_ستاك_استدعاء_ستاك_عرض_افتراضي_CSS` | `heyducky.widgets.call_stack.CallStackView.DEFAULT_CSS` | ثابت |
| `هيدوكي_ويدجيتس_بروجيكت_تري_بروجيكت_تري_افتراضي_CSS` | `heyducky.widgets.project_tree.ProjectTree.DEFAULT_CSS` | ثابت |
| `هيدوكي_ويدجيتس_ديبوج_اوتبوت_ديبوج_اوتبوت_عرض_افتراضي_CSS` | `heyducky.widgets.debug_output.DebugOutputView.DEFAULT_CSS` | ثابت |
| `هيدوكي_ويدجيتس_ريموت_كونيكت_ريموت_كونيكت_سكرين_افتراضي_CSS` | `heyducky.widgets.remote_connect.RemoteConnectScreen.DEFAULT_CSS` | ثابت |
| `هيدوكي_ويدجيتس_ساورك_عرض_ساورك_عرض_افتراضي_CSS` | `heyducky.widgets.source_view.SourceView.DEFAULT_CSS` | ثابت |
| `هيدوكي_ويدجيتس_ستاتوس_بار_فويك_ستاتوس_بار_افتراضي_CSS` | `heyducky.widgets.status_bar.VoiceStatusBar.DEFAULT_CSS` | ثابت |
| `هيدوكي_ويدجيتس_سيتينجس_سكرين_سيتينجس_سكرين_افتراضي_CSS` | `heyducky.widgets.settings_screen.SettingsScreen.DEFAULT_CSS` | ثابت |
| `هيدوكي_ويدجيتس_سيتينجس_سكرين_كيبيندينجس_TEXT` | `heyducky.widgets.settings_screen.KEYBINDINGS_TEXT` | ثابت |
| `هيدوكي_ويدجيتس_فاريابليس_فاريابليس_عرض_افتراضي_CSS` | `heyducky.widgets.variables.VariablesView.DEFAULT_CSS` | ثابت |
| `هيدوكي_ويدجيتس_فولدير_بيكير_فولدير_بيكير_سكرين_افتراضي_CSS` | `heyducky.widgets.folder_picker.FolderPickerScreen.DEFAULT_CSS` | ثابت |
| `هيدوكي_ويدجيتس_كونفيرساتيون_كونفيرساتيون_عرض_افتراضي_CSS` | `heyducky.widgets.conversation.ConversationView.DEFAULT_CSS` | ثابت |
| `هيدوكي_ويدجيتس_هيستوري_سكرين_هيستوري_سكرين_افتراضي_CSS` | `heyducky.widgets.history_screen.HistoryScreen.DEFAULT_CSS` | ثابت |
| `هيدوكي_ي_برومبتس_ديبوجير_سيستيم_برومبت` | `heyducky.ai.prompts.DEBUGGER_SYSTEM_PROMPT` | ثابت |
| `هيدوكي_ي_ورتشيستراتور_MAX_كومباكتيونس` | `heyducky.ai.orchestrator.MAX_COMPACTIONS` | ثابت |
| `هيدوكي_ي_ورتشيستراتور_TYPE_تشيكينج` | `heyducky.ai.orchestrator.TYPE_CHECKING` | ثابت |
| `هيدوكي_ي_ورتشيستراتور_افتراضي_كونتيكست_نافذة` | `heyducky.ai.orchestrator.DEFAULT_CONTEXT_WINDOW` | ثابت |
| `هيدوكي_ي_ورتشيستراتور_ديبوجير_سيستيم_برومبت` | `heyducky.ai.orchestrator.DEBUGGER_SYSTEM_PROMPT` | ثابت |
| `هيدوكي_ي_ورتشيستراتور_كومباكتيون_RATIO` | `heyducky.ai.orchestrator.COMPACTION_RATIO` | ثابت |
| `هيدوكي_ي_ورتشيستراتور_كومباكتيون_برومبت` | `heyducky.ai.orchestrator.COMPACTION_PROMPT` | ثابت |
