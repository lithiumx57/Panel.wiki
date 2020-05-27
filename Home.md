

`  protected function fields(): array`
  `{`
    `return [`
      `xStringField("name", xLabel("نام دسته بندی"), xShowInAdmin()),`
      `xBoolField("approved", xLabel("فعال"), xDefault(true)),`
      `xForeignField("parent", Category::class, "parentCategory", ['name'], null,`
        `xLabel("دسته پدر"),`
        `xConditions(['parent' => 0]),`
        `xDefaultSelectItems([0 => "دسته اصلی"])`
      `)`
    `];`
  `}`
