# 实验四验收记录

姓名：杨欣　学号：2025280305

## 验收对照
预期：四个指定模块与教师框架兼容，二十个场景通过，五份结果文件来自真实执行。实际：python -m src.run_experiment输出20/20，results内含场景JSON、逐事件JSONL、话单、统计与资源阶梯图；中继耗尽为3次尝试2次接通、2条中继占用，复用话单400ms。python -m pytest grading student_tests -q的最终通过输出见evidence/final_tests.txt。提交：核心实现c29975b，完整过程见开发历史。结论：本地自动验收完成；本地验收时尚未执行GitHub PR与云端评分；后续提交阶段单独记录，班级由用户另行确认。

## TDD记录一
功能：资源冲突时必须原子失败。预期：C1占T1后，C2申请用户1002和T1返回False，owners与申请前完全相同，释放C2返回0。命令：python -m pytest student_tests/test_boundaries.py -q。实际失败：教师ResourcePool.acquire尚未实现，抛NotImplementedError，输出evidence/tdd_red.txt。修改：将重复键校验、全量冲突检查放在字典更新之前，释放只遍历本呼叫所有键。通过：相同测试连同基础测试共14项通过，见evidence/tdd_green.txt。提交：失败记录d531c1f，修复并通过0ae7fdd；测试是在实现前编写和运行的。

## TDD记录二
功能：本地号码优先、最长前缀与ASCII数字校验。预期：用户表为21、91时，91判为LOCAL；981在9与98两条完整路由间选择98，group为B；全角数字判INVALID。命令：python -m pytest student_tests/test_boundaries.py -q。实际失败：教师resolve函数抛NotImplementedError，原始输出evidence/tdd_red.txt。修改：先做字符与完整本地号分析，再筛完整路由并按前缀长度选择，最后判断是否仍可继续收号。通过：相同命令涉及的两项先行用例均通过，连同教师基础测试14项通过。提交：失败记录d531c1f，通过0ae7fdd，未替换预期值或改动grading。
