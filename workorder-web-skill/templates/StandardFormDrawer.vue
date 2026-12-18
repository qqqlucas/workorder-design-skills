<template>
  <!-- 集团 Drawer 表单规范：最小 370px / 默认 460px / 宽版 720px / 上限 ≤1200px；45% 蒙层；含填写项禁点蒙层关闭；56px 顶底栏；24px 左右边距 -->
  <a-drawer
    :visible="visible"
    :title="title"
    :width="width"
    :mask-closable="false"
    :destroy-on-close="true"
    wrap-class-name="wo-drawer"
    :body-style="{ padding: '20px 24px 76px', overflowY: 'auto' }"
    @close="handleCancel"
  >
    <a-form-model
      ref="formRef"
      :model="form"
      :rules="rules"
      :layout="isLongLabel ? 'vertical' : 'horizontal'"
      :label-col="isLongLabel ? undefined : { span: 6 }"
      :wrapper-col="isLongLabel ? undefined : { span: 18 }"
    >
      <a-form-model-item label="任务名称" prop="title">
        <a-input v-model="form.title" placeholder="请输入任务名称" />
      </a-form-model-item>
      <a-form-model-item label="计划日期" prop="planRange">
        <!-- 严禁使用原生 <input type="date">，统一使用 ant-design-vue 日期选择器 -->
        <a-range-picker
          v-model="form.planRange"
          value-format="YYYY-MM-DD"
          :placeholder="['开始日期', '结束日期']"
          style="width: 100%;"
        />
      </a-form-model-item>
      <a-form-model-item label="负责人" prop="ownerCode">
        <a-select v-model="form.ownerCode" show-search placeholder="请选择负责人">
          <a-select-option value="emp001">员工A (emp001)</a-select-option>
          <a-select-option value="emp002">员工B (emp002)</a-select-option>
        </a-select>
      </a-form-model-item>
      <a-form-model-item label="说明" prop="remark">
        <a-textarea v-model="form.remark" :rows="3" :max-length="200" placeholder="请输入说明" />
      </a-form-model-item>
    </a-form-model>

    <!-- 固定 56px 底栏：按钮右对齐，由右至左按优先级排列（确定在最右） -->
    <div class="wo-drawer-footer">
      <a-button class="wo-btn-secondary" :disabled="submitting" @click="handleCancel">取消</a-button>
      <a-button type="primary" :loading="submitting" @click="handleSubmit">确定</a-button>
    </div>
  </a-drawer>
</template>

<script>
export default {
  name: 'StandardFormDrawer',
  props: {
    visible: { type: Boolean, default: false },
    title: { type: String, default: '新建记录' },
    width: { type: Number, default: 460 }, // 最小 370px，默认 460px，上限 ≤1200px
    isLongLabel: { type: Boolean, default: false },
  },
  data() {
    return {
      submitting: false,
      form: { title: '', planRange: [], ownerCode: undefined, remark: '' },
      rules: {
        title: [{ required: true, message: '请输入任务名称', trigger: 'blur' }],
        planRange: [{ required: true, type: 'array', message: '请选择计划日期', trigger: 'change' }],
        ownerCode: [{ required: true, message: '请选择负责人', trigger: 'change' }],
      },
    };
  },
  methods: {
    handleCancel() {
      if (this.submitting) return;
      this.$emit('update:visible', false);
    },
    handleSubmit() {
      this.$refs.formRef.validate(async valid => {
        if (!valid) {
          this.$nextTick(() => {
            const firstErr = this.$el && this.$el.querySelector('.has-error');
            if (firstErr && firstErr.scrollIntoView) {
              firstErr.scrollIntoView({ behavior: 'smooth', block: 'center' });
            }
          });
          return;
        }
        this.submitting = true;
        try {
          await new Promise(r => setTimeout(r, 350));
          this.$message.success('提交成功');
          this.$emit('success', { ...this.form });
          this.$emit('update:visible', false);
        } catch (err) {
          this.$message.error((err && err.msg) || '提交失败，请检查表单项后重试');
        } finally {
          this.submitting = false;
        }
      });
    },
  },
};
</script>

<style scoped>
.wo-drawer-footer {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  height: var(--wo-modal-footer-h, 56px);
  padding: 0 var(--wo-modal-padding-x, 24px);
  background: var(--wo-bg-canvas, #fff);
  border-top: 1px solid var(--wo-border-default, #e0e4eb);
  display: flex;
  justify-content: flex-end;
  align-items: center;
  gap: 8px;
}
</style>
