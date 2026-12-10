<template>
  <!-- 集团 Modal 规范：默认 460px、45% 蒙层、含填写项禁点蒙层关闭、56px 顶底栏、文案统一「取消/确定」、提交必切 Loading -->
  <a-modal
    :visible="visible"
    :title="title"
    :width="width"
    :mask-closable="false"
    :destroy-on-close="true"
    centered
    wrap-class-name="wo-modal"
    :body-style="{ maxHeight: 'calc(90vh - 112px)', overflowY: 'auto', padding: '20px 24px' }"
    @cancel="handleCancel"
  >
    <!-- 规则：标签 ≤8 字用左右布局，>8 字用上下布局 -->
    <a-form-model
      ref="formRef"
      :model="form"
      :rules="rules"
      :layout="isLongLabel ? 'vertical' : 'horizontal'"
      :label-col="isLongLabel ? undefined : { span: 6 }"
      :wrapper-col="isLongLabel ? undefined : { span: 18 }"
    >
      <a-form-model-item label="排班名称" prop="planName">
        <a-input v-model="form.planName" placeholder="请输入排班名称" />
      </a-form-model-item>
      <a-form-model-item label="责任班组" prop="teamName">
        <a-select v-model="form.teamName" placeholder="请选择班组">
          <a-select-option value="电解运行甲1班">电解运行甲1班</a-select-option>
          <a-select-option value="焙烧2甲班">焙烧2甲班</a-select-option>
        </a-select>
      </a-form-model-item>
      <a-form-model-item label="负责人" prop="ownerCode">
        <a-select v-model="form.ownerCode" placeholder="请选择负责人">
          <a-select-option value="emp001">员工A (emp001)</a-select-option>
          <a-select-option value="emp002">员工B (emp002)</a-select-option>
        </a-select>
      </a-form-model-item>
      <a-form-model-item label="附件上传">
        <a-upload :before-upload="() => false">
          <a-button class="wo-btn-upload" icon="upload">上传附件</a-button>
        </a-upload>
      </a-form-model-item>
      <a-form-model-item label="备注说明" prop="remark">
        <a-textarea v-model="form.remark" :rows="3" :max-length="200" placeholder="请输入备注说明" />
      </a-form-model-item>
    </a-form-model>

    <!-- 固定 56px 底栏：按钮右对齐，由右至左按优先级排列（确定在最右） -->
    <template slot="footer">
      <a-button class="wo-btn-secondary" :disabled="submitting" @click="handleCancel">取消</a-button>
      <a-button type="primary" :loading="submitting" @click="handleSubmit">确定</a-button>
    </template>
  </a-modal>
</template>

<script>
export default {
  name: 'StandardFormModal',
  props: {
    visible: { type: Boolean, default: false },
    title: { type: String, default: '新建排班计划' },
    width: { type: Number, default: 460 }, // 默认 460px，上限 ≤1000px
    isLongLabel: { type: Boolean, default: false },
  },
  data() {
    return {
      submitting: false,
      form: { planName: '', teamName: undefined, ownerCode: undefined, remark: '' },
      rules: {
        planName: [{ required: true, message: '请输入排班名称', trigger: 'blur' }],
        teamName: [{ required: true, message: '请选择责任班组', trigger: 'change' }],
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
        if (!valid) return;
        this.submitting = true;
        try {
          // 对接 Spring Boot POST 接口，成功自动关闭并刷新列表；失败不关闭并顶部提示具体原因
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
